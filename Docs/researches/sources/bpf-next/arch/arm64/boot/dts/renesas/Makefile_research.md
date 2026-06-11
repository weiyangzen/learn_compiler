# Research: sources/bpf-next/arch/arm64/boot/dts/renesas/Makefile

Source group: `group-000725-a5f350a3956c`
Grouped report: `Docs/researches/groups/group-000725-a5f350a3956c_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/renesas/Makefile`
Purpose: extensive Renesas DT/DTBO build manifest covering RZ/G2, R-Car Gen3/Gen4, RZ/V, RZ/T, and overlay composition tests. It mixes base boards, overlays, composed DTBs, and some per-target DTC warning tuning.

Important symbols/configuration: `dtb-$(CONFIG_ARCH_...)` lines keyed by many SoC config symbols, `<name>-dtbs := base.dtb overlay.dtbo` composition variables, and `DTC_FLAGS_r8a779g3-sparrow-hawk += -Wno-spi_bus_bridge` to suppress a specific dtc warning. The file also exports standalone overlays like `draak-ebisu-panel-aa104xd12.dtbo` under `CONFIG_ARCH_RCAR_GEN3`.

Integration role: central build graph for Renesas boards and overlay test combinations. Risks are mostly in composition correctness and config scoping; the explicit warning suppression is a signal that at least one overlay/topology combination triggers a known dtc diagnostic that is intentionally tolerated.
