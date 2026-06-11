# Research: sources/bpf-next/arch/arm64/boot/dts/sprd/Makefile

Source group: `group-000725-a5f350a3956c`
Grouped report: `Docs/researches/groups/group-000725-a5f350a3956c_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/sprd/Makefile`
Purpose: build manifest for Spreadtrum/Unisoc arm64 DTBs. It emits five board targets under `CONFIG_ARCH_SPRD`.

Important symbols/configuration: one multi-line `dtb-$(CONFIG_ARCH_SPRD)` assignment listing `sc9836`, `sp9860g`, `sp9863a`, `ums512`, and `ums9620` boards. Integration is standard.

Risks/study notes: flat inventory only; no overlay/test logic here. Worth noting the mix of old and newer SoC families in one bucket.
