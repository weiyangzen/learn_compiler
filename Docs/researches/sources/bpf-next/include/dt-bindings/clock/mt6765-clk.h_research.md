# Research: sources/bpf-next/include/dt-bindings/clock/mt6765-clk.h

Source group: `group-003723-1db14f122424`
Grouped report: `Docs/researches/groups/group-003723-1db14f122424_research.md`

## `sources/bpf-next/include/dt-bindings/clock/mt6765-clk.h`
Purpose: MT6765 binding definitions for fixed/top/apmixed/infra/audio/MIPI/MM/image/video/camera domains. Important symbols include the `CLK_TOP_*` source and selector space, infra gates under `CLK_IFR_*`, and small subsystem blocks with `NR_CLK`.
Dependencies/integration: supports DT consumers across modem-adjacent infra, multimedia, and camera subsystems. Risks/study notes: `FIX Clks` and `TOPCKGEN` are both present, so root `CLK_TOP_CLK26M` and later derived clocks coexist; file is organized by provider, not by consumer subsystem.
