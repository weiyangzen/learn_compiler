# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun50i-h616.c

Source group: `group-001187-bb28a9e67cbe`
Grouped report: `Docs/researches/groups/group-001187-bb28a9e67cbe_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun50i-h616.c`
H616 main CCU driver, structurally similar to H6 but expanded for extra PLLs (`pll-ddr1`, `pll-video2`), more peripherals, split GPU clocks (`gpu0` plus critical fallback `gpu1`), and a different audio PLL scheme (`pll-audio-hs` with derived 1x/2x/4x clocks). Key symbols are the large clock/reset descriptors, the CPU/GPU mux+PLL notifiers used to make dynamic rate changes safe, and the probe logic that enables PLL lock/output bits, fixes video dividers, forces USB OHCI source selection, tunes audio divider bits, sets a safe GPU1 fallback rate, and overrides HDMI CEC parent selection. Dependencies are the generic CCU helpers and `ccu-sun50i-h616.h`; risk/study points are the many vendor/manual policy choices embedded in probe, especially bypass indices, fallback clocks, and SDM/audio settings that are necessary for stability but not fully modeled as first-class clock controls.
