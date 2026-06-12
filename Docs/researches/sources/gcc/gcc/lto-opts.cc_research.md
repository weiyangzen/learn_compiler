# Research: sources/gcc/gcc/lto-opts.cc

## Purpose
`lto-opts.cc` serializes the relevant command-line options of the current compilation into the LTO options section so later LTO stages and wrappers can reconstruct compatible driver and target settings.

## Important APIs/Data Structures
- `append_to_collect_gcc_options(struct obstack *, bool *, const char *)`: appends one option token to an obstack-backed shell-style string, escaping embedded single quotes.
- `lto_write_options(void)`: main entry point that gathers default-sensitive flags, explicit decoded options, and optional assembler/offload options, then writes the final NUL-terminated string into `LTO_section_opts`.
- Uses `save_decoded_options` / `save_decoded_options_count`, `cl_options`, and `global_options` as the primary input data structures.
- Writes through `lto_get_section_name`, `lto_begin_section`, `lto_write_data`, and `lto_end_section`.

## Control Flow
`lto_write_options` starts an uncompressed options section and builds a temporary obstack string. It first injects synthetic flags for options whose defaults matter at LTO merge time, such as disabled OpenMP/OpenACC, PIC/PIE mode, control-flow protection mode, debug info, and target offload options. It then iterates through `save_decoded_options`, filtering out frontend-only, driver-only, warning, path-remapping, incremental-cache, and other options that are irrelevant or harmful to replay.

For each surviving option, it appends the canonical tokens into the quoted options string. If `COLLECT_AS_OPTIONS` is set, it prepends assembler options through `prepend_xassembler_to_collect_as_options`. Finally it terminates the buffer with `'\0'`, writes the byte sequence to the section, closes the section, and frees temporary storage.

## Dependencies
- LTO streaming helpers from `lto-streamer.h`.
- GCC option metadata from `opts.h` and global compiler state from `toplev.h`.
- Target hook `targetm.offload_options()` from `target.h`.
- Uses obstacks for string assembly and environment access via `getenv`.

## Integration Points
- The emitted section is consumed later by LTO wrappers and/or later compiler stages that need a replayable command-line view.
- Filtering logic is tightly coupled to GCC's option table metadata (`CL_COMMON`, `CL_TARGET`, `CL_LTO`, `CL_DRIVER`, `CL_WARNING`, `cl_reject_driver`).
- Offload mode changes behavior by excluding normal target-specific options and instead serializing target hook output and `-foffload-options`.

## Risks
- The correctness of LTO option replay depends on subtle inclusion/exclusion rules. Dropping a needed option or preserving one that later drivers reject can break LTO in non-obvious ways.
- The serialized format is a single shell-quoted string; any quoting bug would affect downstream parsing rather than local compilation.
- Several defaults are encoded only when the option was not explicitly set, so changes to GCC default-handling rules need parallel updates here.

## Test/Build Signals
- Build signal is straightforward because the code mostly binds existing option tables to LTO section writers.
- Runtime signal is indirect: successful LTO wrapper invocation and consistent target/debug/OpenMP behavior across compile and link stages show that option capture was sufficient.
- Failures typically surface as mismatched link-time configuration rather than local assertions.
