# Research: sources/bpf-next/include/dt-bindings/clock/sun50i-h6-ccu.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/sun50i-h6-ccu.h`
Purpose: Allwinner H6 main CCU IDs. Important symbols: adds EMCE/VP9/PCIe/HDCP/audio hub domains compared with earlier SoCs, with normal bus/module split. Dependencies/integration: H6 CCU driver and DTS consumers rely on this layout. Risks/study: PCIe and HDMI-related clocks include both ref and bus/control clocks; incorrect selection can produce partial bring-up even if bus gates are enabled.
