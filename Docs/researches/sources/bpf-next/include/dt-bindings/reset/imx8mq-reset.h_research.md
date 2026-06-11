# Research: sources/bpf-next/include/dt-bindings/reset/imx8mq-reset.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/reset/imx8mq-reset.h`
Purpose: i.MX8MQ-family reset IDs with variant notes for i.MX8MM/i.MX8MN. Important symbols: A53 resets, USB/MIPI/PCIe/HDMI/display/GPU/VPU/CSI/DDR/M4 controls, and `RESET_NUM`. Dependencies: none. Integration: DTS reset consumers use these values through the SRC provider, with drivers gating support by variant. Risks/study: inline comments explicitly mark which IDs are unsupported on related SoCs; do not assume the full namespace exists everywhere.
