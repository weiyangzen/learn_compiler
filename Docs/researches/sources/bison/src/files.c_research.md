# Research: sources/bison/src/files.c

- Purpose: Implements Bison's output-file naming policy, generated-file tracking, file prefix mapping, installation-path lookup, and safer file open/close wrappers.
- Important APIs/data structures: Mutable globals from `files.h`; internal `generated_file` array; prefix-map storage via `struct prefix_map`, `prefix_maps`, and `mapped_files`; helpers `concat2`, `file_name_split`, `compute_exts_from_gf`, `compute_exts_from_src`, `compute_file_name_parts`, and prefix-map hash/list helpers.
- Control flow: Option-selected globals seed `compute_output_file_names`, which derives basename pieces from either `-o`, `-b`, `-y`, or the grammar filename, chooses source/header/report extensions, assigns default output paths, and registers each generated file while checking for conflicts with the input file or duplicate outputs.
- Dependencies: `complain.h`, `getargs.h`, `gram.h`, gnulib list/map containers, safer stdio wrappers, relocation helpers, and pathname utilities like `last_component`.
- Integration points: `getargs.c` fills the `spec_*` globals and prefix maps; diagnostics use `pkgdatadir`; `fixits.c` uses `xfopen`; code generation and cleanup use the computed filenames and generated-file registry.
- Risks: The module is stateful and not idempotent unless callers clean up; conflict resolution rewrites invalid outputs to `/dev/null`, which prevents overwrite but can hide downstream misuse if not noticed; prefix mapping caches results and therefore assumes mappings stop changing once lookups begin.
- Test/build signals: `output_file_name_check` emits diagnostics for collisions, `unlink_generated_sources` removes source outputs after late failures, and `pkgdatadir`/`m4path` expose environment overrides for build/runtime verification.
