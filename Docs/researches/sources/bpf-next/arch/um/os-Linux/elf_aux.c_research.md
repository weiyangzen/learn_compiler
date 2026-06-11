# Research: sources/bpf-next/arch/um/os-Linux/elf_aux.c

Source group: `group-000899-f8004f860b9d`
Grouped report: `Docs/researches/groups/group-000899-f8004f860b9d_research.md`

## `sources/bpf-next/arch/um/os-Linux/elf_aux.c`
Purpose: parse host ELF auxiliary vector very early in boot. Important symbols: `scan_elf_aux()`, globals `elf_aux_platform`, `elf_aux_hwcap`. Dependencies: host-provided `envp` layout ending before auxv, `Elf{32,64}_auxv_t`, and AT_HWCAP/AT_PLATFORM entries. Integration role: captures host CPU/platform metadata for later arch setup or compatibility logic. Risks/study notes: depends on raw process startup ABI; no validation beyond walking to `AT_NULL`.
