# Research: sources/bpf-next/arch/powerpc/boot/zImage.ps3.lds.S

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/zImage.ps3.lds.S`
Purpose: PS3-specific linker script. Key traits: places raw kernel blob and DTB before wrapper text/data, defines GOT2 bounds, and aligns initrd/bss separately. Dependencies: PS3 boot path’s direct jump-to-zero assumptions. Role: matches the custom PS3 wrapper flow in `ps3.c` and reset overlay logic. Risks/study: layout differs materially from generic `zImage.lds.S`, so code sharing assumptions do not apply.
