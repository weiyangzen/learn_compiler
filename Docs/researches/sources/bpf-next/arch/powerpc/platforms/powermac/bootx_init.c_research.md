# Research: sources/bpf-next/arch/powerpc/platforms/powermac/bootx_init.c

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powermac/bootx_init.c`
Purpose: very early BootX bootloader handoff code for 32-bit PowerMac, converting BootX boot-info/device-tree blobs into a flattened device tree and transferring control to the real kernel entry.

Important symbols/configuration: BootX compatibility/version macros, optional text console `bootx_printf()`, early property/tree scanners (`bootx_early_getprop`, `bootx_scan_dt_build_strings`, `bootx_scan_dt_build_struct`), flattened DT builder `bootx_flatten_dt()`, display/chosen property augmentation, and final `bootx_init()` which relocates GOT, sets up btext, validates boot info, touches mappings for old BootX, prepares boot params, optionally prepares BATs, then jumps to `__start()`.

Dependencies: BootX structs from `asm/bootx.h`, OF flat-tree token format, btext console, relocation helpers, low-level entrypoint `__start`.

Integration role: this is the compatibility bridge from the classic Mac BootX bootloader environment to the normal Linux early boot ABI.

Risks: extremely fragile early-boot code with manual memory layout, relocation, BAT assumptions, and direct parsing of BootX-specific tree structures. Several old-BootX compatibility paths depend on firmware quirks. Any mismatch in flattened DT offsets/tokens breaks boot before normal diagnostics exist.

Study notes: follow the dataflow: BootX blob -> collect string table -> emit OF flat tree -> reserve memory -> transfer to `__start`. The Makefile flags matter because this object runs before the usual kernel environment exists.
