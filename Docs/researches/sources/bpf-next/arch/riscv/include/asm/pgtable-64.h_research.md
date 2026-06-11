# Research: sources/bpf-next/arch/riscv/include/asm/pgtable-64.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/pgtable-64.h`
RV64 page-table geometry, entry types (`p4d_t`, `pud_t`, `pmd_t`), memory-type encodings, and folding-aware accessors. Important symbols include runtime `pgtable_l4_enabled`/`pgtable_l5_enabled`, Svnapot helpers, Svpbmt/T-Head memory-type selection via `ALT_*`, and leaf/present/set helpers for `pud`, `p4d`, and `pgd`. It integrates the runtime-selectable SV39/SV48/SV57 layout into generic MM code; major risk is that many macros are runtime-dependent, so seemingly constant sizes like `PGDIR_SHIFT` are not compile-time constants on RV64.
