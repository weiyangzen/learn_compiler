# Research: sources/bpf-next/arch/m68k/include/asm/bootinfo.h

Source group: `group-000759-0360fa175d3a`
Grouped report: `Docs/researches/groups/group-000759-0360fa175d3a_research.md`

## `sources/bpf-next/arch/m68k/include/asm/bootinfo.h`
- Wrapper over the UAPI bootinfo record definitions, with optional kernel-side helpers for persisting bootinfo and rewriting a U-Boot command line.
- Integration role is early boot/platform setup. The stubs under `!CONFIG_BOOTINFO_PROC` and `!CONFIG_UBOOT` keep callers simple by making these features compile-time optional no-ops.
