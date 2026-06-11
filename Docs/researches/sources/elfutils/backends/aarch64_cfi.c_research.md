# Research: sources/elfutils/backends/aarch64_cfi.c

Source group: `group-004703-6a4cfd518993`
Grouped report: `Docs/researches/groups/group-004703-6a4cfd518993_research.md`

## `sources/elfutils/backends/aarch64_cfi.c`
Purpose: encodes ABI-default DWARF CFI for AArch64 in `aarch64_abi_cfi()`. It initializes CFA, marks callee-saved GPRs/FPRs with `DW_CFA_same_value`, restores SP from CFA, and sets LR as the return-address register.

Dependencies: DWARF CFA opcodes and `libebl_CPU.h` backend hook conventions. Integration role: fallback unwind metadata when explicit CFI is absent or when tooling needs ABI defaults.

Risks/study notes: the code hardcodes register numbers and `data_alignment_factor = -4`; correctness depends on the backend’s DWARF numbering model. Comments cite the exact ARM ABI docs and are the only local spec breadcrumb.
