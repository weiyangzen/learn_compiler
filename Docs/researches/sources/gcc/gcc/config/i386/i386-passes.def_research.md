# Research: sources/gcc/gcc/config/i386/i386-passes.def

## Purpose
This file declares x86-specific pass-manager edits relative to GCC's generic pass pipeline. It is a declarative list of where i386-only RTL passes should be inserted.

## Important APIs/data structures
- `INSERT_PASS_AFTER`, `INSERT_PASS_BEFORE`, and `REPLACE_PASS` are the supported macros documented at the top of the file.
- The concrete pass insertions are:
  `pass_insert_vzeroupper`, `pass_stv` in two placements, `pass_insert_endbr_and_patchable_area`, `pass_align_tight_loops`, `pass_x86_cse`, `pass_remove_partial_avx_dependency`, and `pass_apx_nf_convert`.
- Comments encode important scheduling rationale, especially the ordering between `pass_stv`, `pass_cse2`, and the `pass_insert_endbr_and_patchable_area` / `pass_align_tight_loops` pair.

## Control flow
- There is no direct executable control flow in this file.
- During pass-pipeline construction, GCC includes this definition file and expands the macros into pass-manager modifications.
- The resulting runtime control flow is:
  x86 hooks cause certain backend passes to run immediately before or after specific generic RTL passes.

## Dependencies
- Depends on the generic GCC pass names referenced in the macros, such as `pass_postreload_cse`, `pass_late_combine`, `pass_cse2`, `pass_shorten_branches`, and `pass_rtl_ifcvt`.
- Depends on pass factory functions declared in `i386-protos.h` and implemented elsewhere (`make_pass_insert_vzeroupper`, `make_pass_stv`, etc.).

## Integration points
- Integrates the x86 backend with GCC's pass manager without embedding target pass wiring directly in C++ code.
- The listed passes correspond to x86-specific ABI cleanup (`vzeroupper`), straight-line vectorization/transform work (`stv`), control-flow hardening (`endbr` and patchable areas), AVX dependency cleanup, target-specific CSE, APX NF conversion, and loop alignment.

## Risks
- Ordering is critical: the file explicitly documents one bug-sensitive requirement around `pass_align_tight_loops` after `pass_insert_endbr_and_patchable_area`.
- Renaming or removing any referenced generic pass would break inclusion-time expansion or alter target pass placement semantics.
- Because this file is declarative, subtle regressions can arise from a single macro move without obvious local compile errors.

## Test/build signals
- Pass-manager construction must succeed for the i386 target; missing pass factories or mismatched macro usage fail at build time.
- Regression tests for CET `endbr`, `vzeroupper` emission, STV transformations, APX NF conversion, and loop alignment placement provide runtime validation of this file's ordering.
- The in-file comments referencing `PR116174` are a signal that pass ordering here has previously caused correctness or code-quality regressions.
