# Research: sources/cmake/Modules/ExternalProject.cmake

## Purpose
`ExternalProject.cmake` is CMake's high-level orchestration layer for downloading, updating, configuring, building, installing, and optionally testing projects that live outside the main source tree. It turns a large declarative option set into a custom target plus a graph of ordered build steps.

## Important APIs/Data Structures
Public APIs in this file are `ExternalProject_Add`, `ExternalProject_Get_Property`, `ExternalProject_Add_Step`, `ExternalProject_Add_StepTargets`, and `ExternalProject_Add_StepDependencies`. The central data model is a utility target whose properties are namespaced as `_EP_*` and `_EP_<step>_*`. Key helpers include `_ep_set_directories` for directory layout, `_ep_extract_configure_command` and `_ep_get_build_command` for command synthesis, `_ep_get_step_stampfile` and `_ep_get_complete_stampfile` for stamp-path generation, and `_ep_write_log_script` for wrapping commands with log capture.

## Control Flow
`ExternalProject_Add` is the entry point. It reads relevant policy states, creates the main utility target, parses the large keyword set into target properties, normalizes directories, optionally resolves relative `GIT_REPOSITORY` URLs through shared helpers, and creates a `complete` custom command that touches final stamp files. It then constructs the canonical step chain by calling `_ep_add_mkdir_command`, `_ep_add_download_command`, `_ep_add_update_command`, `_ep_add_patch_command`, `_ep_add_configure_command`, `_ep_add_build_command`, `_ep_add_install_command`, and `_ep_add_test_command`. `ExternalProject_Add_Step` is the lower-level primitive: it parses per-step arguments, wires dependencies and dependers through stamp files, applies environment modifications, optional logging, terminal usage, and always-run semantics, then emits the step's `add_custom_command`. The surrounding helper functions let callers expose step targets, add explicit file/target dependencies, or query stored properties later.

## Dependencies
The file includes `shared_internal_commands.cmake` earlier in its full implementation and relies on many helpers defined there for SCM downloads, archive download scripts, TLS/netrc handling, and patch/update step generation. It also uses core CMake facilities heavily: custom targets, custom commands, target properties, generated files, generator expressions, and policy inspection. External tools such as `cmake`, `ctest`, `make`, `git`, `svn`, and others enter indirectly through the chosen step implementation.

## Integration Points
This module is a major integration surface for superbuild-style projects. It bridges source acquisition, build configuration, logging, policy compatibility, and cross-project dependencies. The generated utility target can be depended on by the main build, while intermediate step targets can be exposed for dashboards or developer workflows.

## Risks
The module is complex and policy-sensitive. Behavior changes under `CMP0097`, `CMP0114`, `CMP0135`, and `CMP0150`, and the code contains explicit compatibility branches for those policies. Many semantics are encoded in target properties and generated stamp files, so debugging failures can require understanding both configure-time property state and build-time generated scripts. Relative git remote resolution, multi-config handling, and always-run/byproduct interactions are all subtle areas that can cause non-obvious rebuild or update behavior.

## Test/Build Signals
Visible signals include creation of `<name>` utility targets and step targets like `<name>-configure`, stamp files under the computed `STAMP_DIR`, generated cache preload scripts for configure steps, and per-step log wrappers when logging is enabled. Successful end-to-end completion results in `<name>-complete` and `<name>-done` stamp files being touched after the install step.
