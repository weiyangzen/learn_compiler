# Research: sources/bpf-next/arch/loongarch/include/asm/bootinfo.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/bootinfo.h`
Declares boot-time platform metadata and initialization hooks. Important pieces are `loongson_board_info`, `loongson_system_configuration`, firmware argument globals, EFI table pointer, and `io_master()` over the `cores_io_master` bitmap. It integrates early boot/platform setup with topology reporting; the main risk is dependence on externally populated globals and bitmap sizing via `NR_CPUS`/`BITS_PER_LONG`.
