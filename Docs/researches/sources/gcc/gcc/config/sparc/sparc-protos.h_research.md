# Research: sources/gcc/gcc/config/sparc/sparc-protos.h

## Purpose
This header declares the SPARC backend's cross-file interface: prologue/epilogue emitters, compare/branch helpers, addressing and PIC utilities, vector and atomic expanders, output routines, and pass factories.

## Important APIs/Data Structures
- ABI and frame helpers such as `init_cumulative_args`, `sparc_expand_prologue`, `sparc_expand_epilogue`, and `sparc_initial_elimination_offset`.
- Compare/branch and output helpers including `select_cc_mode`, `gen_compare_reg`, `output_cbranch`, `output_v9branch`, `emit_conditional_branch_insn`, and `emit_scc_insn`.
- Addressing/PIC/vector helpers like `sparc_legitimize_reload_address`, `load_got_register`, `sparc_expand_compare_and_swap`, `sparc_expand_vector_init`, and `sparc_expand_vcond_mask`.
- Pass factory `make_pass_work_around_errata`.

## Control Flow
The file has no executable flow; it exposes functions implemented across SPARC backend sources so machine descriptions, target hooks, and other compilation units can call them while preserving type checking.

## Dependencies
The declarations are conditional on `TREE_CODE` and `RTX_CODE`, so consumers must include the right GCC core headers first. Several prototypes also depend on enums and modes defined elsewhere in SPARC headers.

## Integration Points
This is the main compile-time contract tying SPARC backend implementation files together. Machine descriptions and target macros rely on these declarations to reference backend helpers without circular inclusion.

## Risks
It is a high-surface-area interface: signature drift or missing declarations can break many SPARC build paths. Because some declarations are mode- and RTL-sensitive, stale prototypes can compile in some contexts but fail in others.

## Test/Build Signals
The primary signal is successful compilation and linkage of the full SPARC backend. Indirectly, nearly every SPARC codegen regression exercises functions declared here.
