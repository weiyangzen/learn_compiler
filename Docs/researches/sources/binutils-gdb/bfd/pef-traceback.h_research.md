# Research: sources/binutils-gdb/bfd/pef-traceback.h

Source group: `group-000145-d5385b875897`
Grouped report: `Docs/researches/groups/group-000145-d5385b875897_research.md`

## `sources/binutils-gdb/bfd/pef-traceback.h`
- Purpose: compiler-independent definition of AIX/PowerPC traceback table layout used by PEF readers, expressed as masks/macros instead of C bitfields.
- Important symbols/configuration: language constants (`TB_C`, `TB_CPLUSPLUS`, etc.), fixed header `struct traceback_table`, optional extension structs (`traceback_table_tboff`, `_routine`, `_vector`, etc.), and parameter encoding macros like `PARAM_ENCODING`.
- Dependencies: consumed by `pef.c` when parsing traceback tables from code sections; assumes big-endian field decoding is done by caller.
- Integration role: provides the semantic map for function metadata recovery in PEF binaries, especially symbol reconstruction from traceback records.
- Risks: several macros appear typo-prone or outright broken if used literally, e.g. `TB_CL_DIS_INV(x)` references `cl_dis_inv`, `TB_NUM_FPR_SAVED(x)` references `fpr_saved`, `TB_NUM_GPR_SAVED(x)` references `gpr_saved`, and `TB_NUM_FLOATPARAMS(X)` uses mismatched identifier case. The file mostly works because `pef.c` reads raw bytes directly instead of relying on those macros.
- Study notes: treat the structs as layout documentation, not as packed ABI structs. Optional pieces are serialized sequentially, gated by flag bits in the fixed 8-byte header.
