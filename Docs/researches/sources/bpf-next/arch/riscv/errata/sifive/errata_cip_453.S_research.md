# Research: sources/bpf-next/arch/riscv/errata/sifive/errata_cip_453.S

Source group: `group-000855-c142b145cda8`
Grouped report: `Docs/researches/groups/group-000855-c142b145cda8_research.md`

## `sources/bpf-next/arch/riscv/errata/sifive/errata_cip_453.S`
Purpose: replacement trap handlers for SiFive CIP-453 that sign-extend bad addresses before dispatching to normal fault handlers.

Important symbols/configuration: macro `ADD_SIGN_EXT`; exported `sifive_cip_453_page_fault_trp` and `sifive_cip_453_insn_fault_trp`; chooses `do_page_fault` or `do_trap_unknown` depending on `CONFIG_MMU`.

Dependencies/integration: intended to be installed via the SiFive alternative/errata mechanism; uses pt_regs offsets from `asm-offsets.h`.

Risks: low-level trap code is ABI-sensitive; incorrect sign extension or wrong handler target would corrupt exception handling.

Study notes: the workaround is narrowly targeted: fix `PT_BADADDR`, then tail-jump to the standard trap handler.
