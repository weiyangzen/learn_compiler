# Research: sources/bpf-next/arch/microblaze/kernel/head.S

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/kernel/head.S`
Boot entry and earliest MMU setup: disables state inherited from the bootloader, validates/copies FDT and command line, invalidates TLBs, builds early kernel mappings, switches into virtual mode, and eventually calls `machine_early_init`, `mmu_init`, then `start_kernel`. It depends on linker symbols, MMU macros, FDT layout, and reset/vector conventions; the risk is very high because physical/virtual address math, TLB sizing, and early-endian/FDT handling are all hand-coded.
