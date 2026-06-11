# Research: sources/bpf-next/arch/powerpc/boot/wii.c

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/wii.c`
Purpose: Wii platform init and MEM2 firmware carveout fixup. Key symbols: `mipc_infohdr`, `mipc_get_infohdr()`, `mipc_get_mem2_boundary()`, `platform_fixups()`, `EXI_CTRL_ENABLE`. Dependencies: embedded DT, EXI MMIO, USB Gecko probing, DT property editing. Role: initializes heap, enables EXI so USB Gecko probing works, optionally uses Gecko console, and shrinks the second `/memory/reg` range to keep the firmware-reserved MEM2 tail out of Linux RAM. Risks/study: relies on “mini” IPC metadata at fixed MEM2 addresses, with a fallback boundary if unavailable.
