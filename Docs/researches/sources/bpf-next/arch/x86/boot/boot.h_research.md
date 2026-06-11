# Research: sources/bpf-next/arch/x86/boot/boot.h

Source group: `group-000900-30d3b435827e`
Grouped report: `Docs/researches/groups/group-000900-30d3b435827e_research.md`

## `sources/bpf-next/arch/x86/boot/boot.h`
- Purpose: central interface header for real-mode boot code, defining low-level helpers, externs, segmented memory accessors, heap management, BIOS register layout, and function prototypes.
- Important symbols/configuration: `boot_params`, `hdr`, `io_delay()`, FS/GS read-write helpers, `memcmp_fs/gs`, heap macros `GET_HEAP`/`RESET_HEAP`, `struct biosregs`, command-line helpers, early boot subsystem prototypes.
- Dependencies/integration: includes `asm/setup.h`, `asm/asm.h`, `bitops.h`, `ctype.h`, `cpuflags.h`, `io.h`; consumed across nearly all files under `arch/x86/boot/`.
- Integration role: establishes the constrained runtime ABI for setup code, including segmentation tricks used to access low memory and the boot parameter block.
- Risks: many helpers assume absolute pointers below 1MB or real-mode segment rules; heap management is bump-only with no bounds enforcement besides `heap_free()`.
- Study notes: `cmdline_find_option*()` wrappers intentionally reject command-line pointers at or above `0x100000`, because setup code cannot safely access them there.
