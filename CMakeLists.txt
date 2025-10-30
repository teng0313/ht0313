cmake_minimum_required(VERSION 3.10)
project(layout_design)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_BUILD_TYPE Debug)

file(GLOB SOURCES "src/*.cpp")
include_directories(include)
add_executable(${PROJECT_NAME} ${SOURCES})

# 编译器特定选项
if(MSVC)
    # MSVC 警告等级 W4，高警告但不要将警告当作错误
    target_compile_options(${PROJECT_NAME} PRIVATE /W4)
    # MSVC 不支持 GCC/Clang 的 Address/Undefined Sanitizer
else()
    # GCC/Clang 警告
    target_compile_options(${PROJECT_NAME} PRIVATE -Wall -Wextra -Wpedantic -Werror)

    # Address/Undefined Sanitizer
    set(SANITIZER "-fsanitize=address,undefined" "-fno-omit-frame-pointer")
    target_compile_options(${PROJECT_NAME} PRIVATE ${SANITIZER})
    target_link_options(${PROJECT_NAME} PRIVATE ${SANITIZER})
endif()
