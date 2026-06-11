# Research: sources/bpf-next/arch/riscv/mm/init.c

Source group: `group-000861-1ba7c6c90fa6`
Grouped report: `Docs/researches/groups/group-000861-1ba7c6c90fa6_research.md`

## `sources/bpf-next/arch/riscv/mm/init.c`
- Purpose and integration: core early/late memory-management bring-up, including bootmem reservation, SATP mode selection, page-table creation, fixmap/trampoline setup, linear mapping, KASLR relocation support, crashkernel reservation, memory hotplug helpers, and execmem ranges.
- Key symbols/config/deps/risks: `setup_vm()`, `setup_vm_final()`, `create_pgd_mapping()` family, `kernel_map`, `satp_mode`, and `pt_ops` are the key orchestration pieces. Study the staged boot model carefully: MMU-off early mapping, fixmap-assisted page-table construction, then final swap to `swapper_pg_dir`; many invariants are enforced only by comments and `BUG_ON`s.
