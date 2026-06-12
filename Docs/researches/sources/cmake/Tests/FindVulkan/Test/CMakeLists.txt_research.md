# Research: sources/cmake/Tests/FindVulkan/Test/CMakeLists.txt

## Purpose
This file locates Vulkan and wires the result into the test build; defines build targets such as test_tgt, test_var, test_tgt_dl, test_var_dl.

## Important APIs/Data Structures
- CMake commands: cmake_minimum_required, cmake_policy, project, include, set, if, list, endif, find_package, add_executable.
- Imported targets or namespaces referenced: Vulkan::Vulkan, Vulkan::Headers, Vulkan::glslang, Vulkan::shaderc_combined, Vulkan::SPIRV-Tools, Vulkan::MoltenVK, Vulkan::volk, Vulkan::dxc_lib, Vulkan::glslc, Vulkan::glslangValidator.
- Key CMake variables: components, Vulkan_INCLUDE_DIRS, Vulkan_LIBRARIES, CMAKE_DL_LIBS, CMAKE_COMMAND, Vulkan_GLSLC_EXECUTABLE, CMAKE_CURRENT_LIST_DIR, Vulkan_GLSLANG_VALIDATOR_EXECUTABLE, Vulkan_dxc_EXECUTABLE.
- Source/config inputs mentioned directly: main.c, main-dynamicVulkanLoading.cpp, main-glslang.cxx, main-shaderc_combined.cxx, main-SPIRV-Tools.c, main-MoltenVK.cxx, main-volk.cxx, main-dxc_lib.cxx.

## Control Flow
- Starts by declaring the `TestFindVulkan C CXX` project context.
- Enables CTest integration so the targets can be exercised as tests.
- Runs `find_package` for Vulkan before consumers are declared.
- Creates targets in sequence: test_tgt, test_var, test_tgt_dl, test_var_dl, test_tgt_glslang, test_tgt_shaderc_combined.
- Registers test entry points: test_tgt, test_var, test_tgt_dl, test_var_dl, test_tgt_glslang, test_tgt_shaderc_combined.

## Dependencies
- External package discovery depends on: Vulkan.
- Linked/imported targets include: Vulkan::Vulkan, Vulkan::Headers, Vulkan::glslang, Vulkan::shaderc_combined, Vulkan::SPIRV-Tools, Vulkan::MoltenVK, Vulkan::volk, Vulkan::dxc_lib.
- Local file dependencies referenced from this script: main.c, main-dynamicVulkanLoading.cpp, main-glslang.cxx, main-shaderc_combined.cxx, main-SPIRV-Tools.c, main-MoltenVK.cxx, main-volk.cxx, main-dxc_lib.cxx.
- CTest is part of the build flow for running the resulting checks.

## Integration Points
- Sits inside a leaf test directory and is invoked by a parent `ctest --build-and-test` wrapper or by the test driver directly.
- CTest consumes the registered tests (`test_tgt` and peers) as the observable pass/fail integration point.
- Adjacent source files are built into `test_tgt` or sibling targets defined here.

## Risks
- Behavior is environment-sensitive because package discovery depends on installed SDKs, library layouts, and toolchain search paths.

## Test/Build Signals
- Configured under project declaration `TestFindVulkan C CXX`.
- Test registrations present: test_tgt, test_var, test_tgt_dl, test_var_dl, test_tgt_glslang, test_tgt_shaderc_combined, test_tgt_SPIRV-Tools, test_tgt_MoltenVK.
- Build targets declared: test_tgt, test_var, test_tgt_dl, test_var_dl, test_tgt_glslang, test_tgt_shaderc_combined, test_tgt_SPIRV-Tools, test_tgt_MoltenVK.
- Positive configuration requires `find_package` to resolve Vulkan.
