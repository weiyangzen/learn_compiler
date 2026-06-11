# Research: sources/elfutils/backends/riscv_retval.c

Source group: `group-004704-2be55983f4f9`
Grouped report: `Docs/researches/groups/group-004704-2be55983f4f9_research.md`

## `sources/elfutils/backends/riscv_retval.c`
Purpose: implements RV64 LP64/LP64F/LP64D return-value ABI logic, including limited aggregate flattening. Important symbols: size helpers, `pass_in_gpr_lp64`, `pass_in_fpr_lp64f/d`, `pass_by_ref`, `flatten_aggregate_arg`, `pass_by_flattened_arg`, and dispatcher `riscv_return_value_location_lp64ifd`; dependencies are DWARF traversal plus ELF float-ABI flags. Integration role: most nuanced RISC-V ABI hook here, selecting GPR vs FPR returns based on scalar kind, float ABI, and simple struct flattening. Risk is intentionally incomplete flattening: only very simple one- or two-member homogeneous structs are handled.
