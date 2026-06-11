# Research: sources/bpf-next/include/dt-bindings/clock/meson8b-clkc.h

Source group: `group-003723-1db14f122424`
Grouped report: `Docs/researches/groups/group-003723-1db14f122424_research.md`

## `sources/bpf-next/include/dt-bindings/clock/meson8b-clkc.h`
Purpose: full Meson8b clock tree ID list covering PLLs, fabric clocks, peripheral gates, video pipeline clocks, Mali/VPU/VDEC clocks, and derived dividers/selectors. Important symbols include foundational roots (`CLKID_PLL_*`, `CLKID_FCLK_DIV*`), large gate ranges (`CLKID_UART0`, `CLKID_USB0`, etc.), and many derived video/audio clock chain nodes (`CLKID_VCLK*`, `CLKID_CTS_*`).
Dependencies/integration: this is the ABI between DT and the Meson8b clock controller driver’s internal clock array ordering. Risks/study notes: numbering is sparse in places (`129/130`, `188` skipped) and mixes composite clock pieces with end-user leaf clocks, so reordering or assuming continuity would break DT compatibility.
