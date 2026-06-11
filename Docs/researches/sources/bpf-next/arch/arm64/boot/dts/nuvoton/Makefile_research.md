# Research: sources/bpf-next/arch/arm64/boot/dts/nuvoton/Makefile

Source group: `group-000725-a5f350a3956c`
Grouped report: `Docs/researches/groups/group-000725-a5f350a3956c_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/nuvoton/Makefile`
Purpose: Kbuild manifest for Nuvoton arm64 DTBs. It conditionally builds MA35D1 and NPCM845 board blobs.

Important symbols/configuration: `CONFIG_ARCH_MA35` enables `ma35d1-*` boards; `CONFIG_ARCH_NPCM` enables `nuvoton-npcm845-evb.dtb`. Integration is standard Kbuild DT enumeration.

Risks/study notes: low logic complexity; main risk is keeping config symbol to board list mapping current as new boards are added. Useful as a quick index of supported Nuvoton reference targets in this tree slice.
