# Research: sources/binutils-gdb/gdb/vax-tdep.h

Source group: `group-000402-ecbd967ea8dc`
Grouped report: `Docs/researches/groups/group-000402-ecbd967ea8dc_research.md`

## `sources/binutils-gdb/gdb/vax-tdep.h`
- Purpose: VAX architectural constants shared by target-dependent/native code.
- Content: defines `enum vax_regnum` for key register numbers (`R0`, `R1`, `AP=12`, `FP`, `SP`, `PC`, `PS`) and `#define VAX_NUM_REGS 17`.
- Integration role: establishes the register numbering contract used by regcache population, unwinding, ABI return logic, and native ptrace/PCB code.
- Risks: tiny but ABI-critical; any mismatch with actual OS register layouts would corrupt register transfer everywhere.
- Study notes: use this as the authoritative index map when reading VAX register loops in both `vax-tdep.c` and `vax-bsd-nat.c`.
