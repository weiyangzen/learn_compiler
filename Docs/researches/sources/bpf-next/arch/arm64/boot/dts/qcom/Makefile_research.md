# Research: sources/bpf-next/arch/arm64/boot/dts/qcom/Makefile

Source group: `group-000725-a5f350a3956c`
Grouped report: `Docs/researches/groups/group-000725-a5f350a3956c_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/qcom/Makefile`
Purpose: very large Qualcomm DT/DTBO build manifest for arm64. It lists base boards, overlay-only artifacts, and synthetic overlay-application test DTBs assembled from base DTB plus one or more DTBOs.

Important symbols/configuration: standard `dtb-$(CONFIG_ARCH_QCOM)` entries are mixed with `<name>-dtbs := base.dtb overlay.dtbo ...` composition variables. Patterns include EL2 overlay variants, camera/mezzanine overlays, and direct `.dtbo` export lines where the overlay itself is also built.

Integration role: this file is the authoritative build graph for Qualcomm DT targets in this subtree. Risks are naming/composition drift and accidental mismatch between generated combined DTB names and underlying overlay sets; there is also one visible oddity where `talos-evk-camera-imx577.dtbo` is added via `dtb-$(CONFIG_ARCH_QCOM)` directly, which is intentional if the overlay artifact itself should be emitted.
