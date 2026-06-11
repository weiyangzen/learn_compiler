# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/shadowacpi.c

Source group: `group-001746-78524ac5f733`
Grouped report: `Docs/researches/groups/group-001746-78524ac5f733_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/shadowacpi.c`
Purpose: ACPI `_ROM` BIOS shadow backend, with fast and slow read strategies. Important symbols: `acpi_read_bios()`, `acpi_read_fast()`, `acpi_read_slow()`, `acpi_init()`, and exported `nvbios_acpi_fast` / `nvbios_acpi_slow`. Dependencies/integration: ACPI/X86-only, plugged into `shadow.c` as alternative BIOS sources. Risks/study: fast mode deliberately violates ACPI’s 4 KiB expectation and relies on scoring fallback to slow mode if the platform truncates reads.
