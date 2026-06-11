# Research: sources/bpf-next/include/dt-bindings/clock/sun55i-a523-ccu.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/sun55i-a523-ccu.h`
Purpose: Allwinner A523 main CCU binding, notably richer than prior sunxi generations. Important symbols: many pre-divided `PLL_PERIPH0/1` outputs, separate GPU/NPU/video/audio PLL families, abundant bus/module clocks, multi-display/TCON/DSI/EDP/CSI/NPU entries. Dependencies/integration: central ABI for A523 CCU provider. Risks/study: many clocks are pre-derived frequency-specific outputs; consumers should treat them as distinct stable IDs, not infer frequency math from names alone.
