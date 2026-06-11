# Research: sources/bpf-next/arch/arm64/boot/dts/rockchip/Makefile

Source group: `group-000725-a5f350a3956c`
Grouped report: `Docs/researches/groups/group-000725-a5f350a3956c_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/rockchip/Makefile`
Purpose: large Rockchip DT/DTBO build manifest with both base DTs and explicit overlay-application tests. It covers many SoCs from PX30 through RK3588.

Important symbols/configuration: regular `dtb-$(CONFIG_ARCH_ROCKCHIP)` entries include both `.dtb` and standalone `.dtbo` outputs. A dedicated comment block explains the overlay test convention, and the bottom section uses `<test>-dtbs := <base>.dtb <overlay>.dtbo ...` to build composed DTBs that validate real-world overlay stacks.

Integration role: build inventory plus self-checking overlay composition framework. Risks/study notes: this Makefile is unusually didactic and is a good reference for how arm64 DT overlay tests are wired in Kbuild. A visible quirk is reuse of `rk3588-edgeble-neu6a-wifi.dtbo` for the `neu6b` composed target; that may be intentional cross-board reuse or something to verify.
