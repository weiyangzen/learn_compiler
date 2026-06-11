# Research: sources/bpf-next/arch/microblaze/kernel/setup.c

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/kernel/setup.c`
Top-level arch init glue plus very early machine setup. Important items are the per-CPU saved-state variables, `.data` `cmd_line`, `setup_arch()`, `machine_early_init()`, `time_init()`, and optional debugfs exposure of `tlb_skip`; it depends on memory setup, OF, CPU/cache init, PCI init, timer registration, and linker symbols. Risks are concentrated in `machine_early_init()`: BSS clearing, ROMFS relocation for uClinux, IVT copying into low memory, and boot-time MSR/vector assumptions.
