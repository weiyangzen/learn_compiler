# Research: sources/binutils-gdb/gas/output-file.c

Source group: `group-000211-0b5a76daeb49`
Grouped report: `Docs/researches/groups/group-000211-0b5a76daeb49_research.md`

## `sources/binutils-gdb/gas/output-file.c`
- Purpose: output BFD creation/finalization and shutdown sequencing for assembler state.
- `output_file_create`: rejects stdout, opens output BFD with `bfd_openw`, validates `TARGET_FORMAT`, sets object format and `TARGET_ARCH`/`TARGET_MACH`, and enables `BFD_TRADITIONAL_FORMAT` when requested.
- `output_file_close`: closes the BFD with either `bfd_close` or `bfd_close_all_done` depending on `flag_always_generate_output` and `had_errors()`, optionally unlinks output if `keep_it` is false, then tears down assembler subsystems in order (`md_end`, `obj_end`, `macro_end`, `expr_end`, `read_end`, `symbol_end`, `subsegs_end`).
- Leak-check path: `stash_frchain_obs` detaches fragment-chain obstacks from section info before BFD close and passes them to `subsegs_end`.
- Dependencies/integration: heavily tied to BFD, section/fragment metadata, error reporting, and subsystem lifecycle functions from across GAS.
- Risks/study notes: ordering is critical; `stdoutput` is nulled early to prevent recursive close/fatal loops. Cleanup side effects after `bfd_close` mean backend/state accesses must stop before teardown completes.
