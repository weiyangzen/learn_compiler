# Research: sources/gcc/gcc/config/nvptx/mkoffload.cc

## Purpose
This is the NVPTX offload-image generation tool. It drives the NVPTX offload compiler, parses the generated PTX plus mapping annotations, converts PTX objects into a C source blob, registers the resulting image with libgomp, and then compiles that C source for the host side.

## Important APIs/data structures
- `id_map`: linked-list node for PTX symbol mappings, with `ptx_name` and optional launch-dimension text.
- Global mapping lists: `func_ids`, `ind_func_ids`, `var_ids`.
- Tempfile tracking globals and cleanup helpers: `tool_cleanup`, `mkoffload_cleanup`, `maybe_unlink`.
- Environment/path helpers: `xputenv`, `parse_env_var`, `free_array_of_ptrs`, `access_check`.
- File/parse helpers: `read_file`, `record_id`, `process`.
- Compilation helpers: `compile_native`.
- `main`: argument parsing, compiler discovery, invoking the offload compiler, reading `omp_requires`, PTX processing, and host compilation.
- Emits C data structures such as `ptx_objs`, `var_mappings`, `func_mappings`, `ind_func_mappings`, and `nvptx_data`, plus constructor/destructor registration calls to `GOMP_offload_register_ver` and `GOMP_offload_unregister_ver`.

## Control flow
`main` initializes diagnostics, registers cleanup, locates the offload compiler, expands `@file` arguments, and parses flags like `-foffload-abi=`, `-fopenmp`, `-fopenacc`, `-fPIC`, and dumpbase settings. It then invokes the NVPTX compiler to produce an intermediate PTX file and an `omp_requires` side file, reads those outputs, and calls `process`. `process` reads the full PTX input, splits concatenated PTX objects, copies them into escaped C strings, scans `//:` mapping directives, optionally emits reverse-offload tables with CUDA-version workarounds, builds metadata arrays, and prints constructor/destructor registration code. Finally `compile_native` compiles the generated C source with the host compiler using forwarded ABI options.

## Dependencies
- GCC support libraries: `obstack`, diagnostics, internationalization, collect utilities.
- libgomp constants via `gomp-constants.h`.
- Host environment variables including `COLLECT_GCC`, `COLLECT_GCC_OPTIONS`, `COMPILER_PATH`, `GCC_EXEC_PREFIX`, `LIBRARY_PATH`, and `GCC_OFFLOAD_OMP_REQUIRES_FILE`.
- External helper functions/macros such as `fork_execute`, `expandargv`, `GCC_INSTALL_NAME`, `GOMP_VERSION_PACK`, `startswith`, `endswith`, `fatal_error`, and `warning_at`.

## Integration points
- Sits between GCC’s offload compilation pipeline and libgomp’s runtime registration API.
- Consumes PTX annotated by the NVPTX backend, including `VAR_MAP`, `FUNC_MAP`, and `IND_FUNC_MAP` comment directives.
- Produces host object code that embeds device PTX and registers it at load/unload time.

## Risks
- The parser assumes compiler-generated PTX is well formed and explicitly “can die horribly” otherwise.
- Environment handling is delicate; missing `COLLECT_GCC_OPTIONS` or bad path restoration breaks the pipeline.
- Reverse-offload handling contains architecture/version-specific workarounds and disables generation for `sm_30`, so maintenance depends on CUDA/PTX evolution.
- The tool only supports offloading in LP64 mode for the PTX generation path noted here.

## Test/build signals
- Strong signals include end-to-end OpenMP/OpenACC offload tests, reverse-offload tests, and temp-file cleanup behavior.
- The code contains explicit warnings/fatals for malformed PTX, missing toolchain state, and invalid option combinations.
- Constructor/destructor registration emission and the `omp_requires` side-file path are key build-time integration checkpoints.

