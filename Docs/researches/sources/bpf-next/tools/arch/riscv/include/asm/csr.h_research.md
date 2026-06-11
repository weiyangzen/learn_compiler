# Research: sources/bpf-next/tools/arch/riscv/include/asm/csr.h

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/riscv/include/asm/csr.h`
- Purpose: large RISC-V CSR/constants header for status bits, SATP/HGATP layouts, interrupt/exception causes, CSR numbers, AIA/H extension state, and inline CSR accessors.
- Important symbols and deps: many `SR_*`, `SATP_*`, `CAUSE_*`, `IRQ_*`, `CSR_*` constants plus `csr_read/write/set/clear/swap` helpers. Behavior is heavily conditioned on `CONFIG_64BIT` and `CONFIG_RISCV_M_MODE`.
- Integration/risk/study notes: this is the core architectural register contract for RISC-V tools code. The same symbolic helpers retarget supervisor vs machine mode depending on config, so consumers must understand which privilege model the build selected.
