# Research: sources/bpf-next/include/dt-bindings/clock/sunplus,sp7021-clkc.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/sunplus,sp7021-clkc.h`
Purpose: Sunplus SP7021 clock controller IDs for gates and PLL outputs. Important symbols: gate clocks `0..63`, PLLs `64..72`, and `CLK_MAX 73`; naming mixes peripheral buses and block-level enables. Dependencies/integration: single-provider ABI for SP7021 clock controller and DTS consumers. Risks/study: unlike many other headers, gate and PLL IDs share one contiguous namespace, so code must branch on ID range or explicit metadata.
