# Research: sources/cmake/Modules/FindVulkan.cmake

## Purpose
This module finds the Vulkan SDK’s core headers and loader library plus a growing set of SDK tools and optional libraries such as `glslc`, `glslang`, `shaderc`, `SPIRV-Tools`, `MoltenVK`, `dxc`, and `volk`. It is a modern multi-component finder that creates a broad imported-target surface.

## Important APIs/Data Structures
- Core variables: `Vulkan_FOUND`, `Vulkan_VERSION`, `Vulkan_INCLUDE_DIRS`, `Vulkan_LIBRARIES`.
- Component result flags like `Vulkan_glslc_FOUND`, `Vulkan_glslang_FOUND`, `Vulkan_dxc_lib_FOUND`.
- Imported targets: `Vulkan::Vulkan`, `Vulkan::Headers`, tool executables, and many component libraries.
- Helper function `_Vulkan_set_library_component_found`.
- Environment hint `VULKAN_SDK`.

## Control Flow
The module normalizes component requests, implicitly appending `glslc` and `glslangValidator` for backward compatibility. It derives include/bin/lib hints from `VULKAN_SDK`, including Windows architecture-specific subdirectories and Apple MoltenVK layouts. It then performs `find_path`, `find_library`, and `find_program` searches for the core SDK and requested components, computes `*_FOUND` booleans, parses `vulkan_core.h` for `Vulkan_VERSION`, optionally parses MoltenVK headers for `Vulkan_MoltenVK_VERSION`, and finalizes success with FPHSA using component handling. If successful, it constructs imported targets with configuration-specific locations and transitive link relations.

## Dependencies
- `FindPackageHandleStandardArgs`.
- Vulkan SDK file layout and headers.
- Platform facts from CMake variables and environment variables.

## Integration Points
Projects can use `find_package(Vulkan COMPONENTS ...)` and link imported targets directly. Shader compilation workflows, runtime loader-only use via `Vulkan::Headers`, and iOS validation-layer linkage are all explicitly supported.

## Risks
This module encodes many SDK layout assumptions and platform-specific branches, so SDK packaging changes can break discovery. Windows debug/release ABI mismatches are explicitly warned about. The component graph is only partly modeled, and backward-compatible implicit components may surprise callers expecting strict component semantics.

## Test/Build Signals
Signals include header/library presence, version parsing from `vulkan_core.h`, and component-specific executable/library resolution. `find_package_handle_standard_args(Vulkan HANDLE_COMPONENTS ...)` is the final gate, and target creation reflects whether debug/release artifacts were discovered separately.
