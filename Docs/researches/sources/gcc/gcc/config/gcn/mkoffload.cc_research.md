# Research: sources/gcc/gcc/config/gcn/mkoffload.cc

## Purpose
This program is GCC's AMD GCN offload-image builder. It drives the device-side compile, rewrites intermediate assembly and optional debug sections, links a HSACO object, embeds that object and metadata into generated C code, and finally recompiles the C wrapper with the host compiler so libgomp can register the offload image at runtime.

## Important APIs/Data Structures
- Global state:
  - `enum offload_abi offload_abi`
  - `const char *offload_abi_host_opts`
  - `enum elf_arch_code elf_arch`
  - `uint32_t elf_flags`
  - `int gcn_stack_size`
  - cleanup obstack `files_to_cleanup`
- ELF/feature helpers:
  - `enum elf_arch_code` generated from `gcn-devices.def`
  - bit macros for XNACK, SRAM ECC, and generic version fields in `elf_flags`
  - fallback AMDGPU relocation constants when system headers lack them
- Utility functions:
  - `tool_cleanup`, `mkoffload_cleanup`, `maybe_unlink`
  - `xputenv`
  - `parse_env_var`, `free_array_of_ptrs`, `access_check`
- Transformation functions:
  - `copy_early_debug_info`
  - `process_asm`
  - `process_obj`
  - `compile_native`
  - `get_arch`, `get_arch_name`, `check_for_missing_lib`
- Generated wrapper-side structures emitted into the C file:
  - `hsa_kernel_description`
  - `gcn_image`
  - `gcn_data`

## Control Flow
- `main` initializes diagnostics, derives the configured default `-march`, registers `atexit` cleanup, and locates the device compiler named by `GCC_INSTALL_NAME` using `COLLECT_GCC`, its directory, and `COMPILER_PATH`.
- It expands `@file` arguments, scans options, and records ABI, host opts, offload mode (`-fopenmp` xor `-fopenacc`), PIC mode, XNACK/SRAM overrides, dump prefixes, `-march`, and `-mstack-size`. It also rewrites placeholder host library names like `-l_GCC_m` into device-library flags.
- `check_for_missing_lib` validates the selected architecture against configured multilibs and can abort with a suggestion to use the generic architecture.
- The program then derives default `elf_flags` from `gcn-devices.def` for XNACK, SRAM ECC, and generic code-object version.
- Compiler-pass setup builds a `driver -S -xlto ...` argument vector that emits device assembly and writes `omp_requires` bits to a temp file via `GCC_OFFLOAD_OMP_REQUIRES_FILE`.
- In the LP64 path, the first compiler pass runs, `omp_requires` is read back, and `process_asm` parses the assembly:
  - preserves most code
  - strips problematic offload tables from direct use
  - injects global symbols for offload variable/function tables
  - collects kernel names, OpenACC dims, and register-count metadata
  - emits C helper code for runtime setup, optional `GCN_STACK_SIZE`, and `HSA_XNACK` checks.
- The assemble/link pass builds the HSACO object, optionally augmenting it with copied debug-only objects from input `.o` files through `copy_early_debug_info`.
- `process_obj` embeds the HSACO object with `#embed`, emits registration data structures, and defines constructor/destructor hooks that call `GOMP_offload_register_ver` and `GOMP_offload_unregister_ver`.
- Finally `compile_native` recompiles the generated C wrapper with the host compiler, passing the recorded ABI host options and dumpbase settings.

## Dependencies
- Includes GCC driver/runtime infrastructure: diagnostics, collect utilities, config defaults, multilib support, and OpenMP/OpenACC constants.
- Depends on `gcn-devices.def` for architecture ids, names, feature defaults, and generic-architecture relationships.
- Uses `simple-object` helpers to copy `.gnu.debuglto_*` sections from host objects.
- Expects environment variables such as `COLLECT_GCC`, `COLLECT_GCC_OPTIONS`, `COMPILER_PATH`, `LIBRARY_PATH`, and `GCC_EXEC_PREFIX`.
- Relies on libgomp registration symbols and AMDGPU ELF conventions.

## Integration Points
- Sits between GCC's LTO/device compilation phase and the final host link, producing the registration object that libgomp loads for GCN execution.
- Communicates with the compiler pass through temp files and environment variables, especially `GCC_OFFLOAD_OMP_REQUIRES_FILE`.
- Interacts with generated device assembly conventions: `.gnu.offload_*` sections, `.amdgpu_metadata`, and `OPENACC-DIMS` comments.
- The emitted constructor/destructor interface ties directly into libgomp's offload plugin ABI and the `__OFFLOAD_TABLE__` symbol provided by GCC's offload infrastructure.

## Risks
- `copy_early_debug_info` only supports host relocations from x86_64 and asserts on unexpected relocation types, so portability is intentionally narrow.
- Assembly parsing in `process_asm` is format-sensitive and assumes compiler-emitted section markers and metadata shapes remain stable.
- Environment handling is delicate: the code temporarily unsets several search-path variables before device linking and restores them later.
- The LP64-only implementation means ILP32 currently passes through without the main offload-image generation path.
- XNACK/runtime setup combines compile-time defaults, command-line overrides, and `omp_requires`; mismatches can degrade to host fallback and only emit a warning.

## Test/Build Signals
- The file contains numerous `fatal_error`, `gcc_assert`, and `gcc_unreachable` checks that turn malformed inputs or unsupported combinations into hard build failures.
- Temporary-file creation, debug-section copying, assembly rewrite, and host recompilation are all explicit pipeline stages, so integration failures should localize to a stage.
- Practical validation comes from OpenMP/OpenACC offload tests, especially cases covering XNACK requirements, debug info preservation, reverse offload tables, and multilib `-march` selection.
