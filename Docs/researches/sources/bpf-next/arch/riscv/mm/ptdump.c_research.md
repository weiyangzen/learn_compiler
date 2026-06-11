# Research: sources/bpf-next/arch/riscv/mm/ptdump.c

Source group: `group-000862-b2ed0ad70b80`
Grouped report: `Docs/researches/groups/group-000862-b2ed0ad70b80_research.md`

## `sources/bpf-next/arch/riscv/mm/ptdump.c`
- Purpose: debugfs-backed page-table dumper plus W+X mapping checker for RISC-V kernel and EFI address spaces.
- Important symbols/config: `struct pg_state` tracks contiguous mapping ranges; `pte_bits[]` formats PTE flags including `SVPBMT`, `NAPOT`, and software bits; `ptdump_walk()`, `ptdump_show()`, and `ptdump_check_wx()` are the main walkers; `ptdump_init()` populates address markers and registers `kernel_page_tables` and optional `efi_page_tables`.
- Dependencies: generic `ptdump` walker API, `debugfs`, `seq_file`, EFI, KASAN, sparsemem/vmemmap, and arch globals like `kernel_map`, `pgtable_l4_enabled`, `pgtable_l5_enabled`.
- Integration/risk/study notes: output stability depends on config and runtime paging mode; `note_page()` coalesces ranges based on protection/level/marker boundaries, so formatting logic matters as much as traversal; W+X detection is informational but security-relevant.
