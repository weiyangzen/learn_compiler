# Research: sources/bpf-next/arch/arm64/boot/dts/ti/Makefile

Source group: `group-000725-a5f350a3956c`
Grouped report: `Docs/researches/groups/group-000725-a5f350a3956c_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/ti/Makefile`
Purpose: large TI K3 DT/DTBO build manifest plus overlay application tests. It groups outputs by SoC family and globally enables DTC overlay symbol support.

Important symbols/configuration: `dtb-$(CONFIG_ARCH_K3)` entries cover base boards and standalone overlays; `<name>-dtbs := base.dtb overlay.dtbo ...` variables define build-time composed DTBs; final `dtb- += ...` exposes those tests when enabled; global `DTC_FLAGS := -@` turns on symbol generation for the whole subtree. Comments explain grouping by SoC and distinguish build-time tests from normal board outputs.

Integration role: this is both product manifest and overlay validation harness for TI K3 boards. Risks/study notes: because `-@` is global, TI avoids per-board flag drift seen in some other vendor trees. The long `dtb- += ...` test list is important ABI/build plumbing: forgetting to add a composed target there would keep the composition variable unused.
