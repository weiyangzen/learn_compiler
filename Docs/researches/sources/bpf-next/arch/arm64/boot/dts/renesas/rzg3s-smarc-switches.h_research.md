# Research: sources/bpf-next/arch/arm64/boot/dts/renesas/rzg3s-smarc-switches.h

Source group: `group-000725-a5f350a3956c`
Grouped report: `Docs/researches/groups/group-000725-a5f350a3956c_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/renesas/rzg3s-smarc-switches.h`
Purpose: board-configuration header that encodes expected positions of physical switches on the RZ/G3S SMARC module/carrier. It lets DTS include switch assumptions symbolically.

Important symbols/configuration: generic `SW_OFF`/`SW_ON`, then board defaults `SW_CONFIG2`, `SW_CONFIG3`, and `SW_OPT_MUX4` with comments documenting routing implications (eMMC vs uSD0, SD2 vs SCIF1/SSI0/IRQs, SER0 to M.2 Key E vs PMOD1). Integration role is board DTS parameterization without repeating switch-state comments.

Risks/study notes: these are compile-time assumptions about physical strap positions; if the actual board switch settings differ, the built DT may describe unreachable hardware. The comments are the real value here because they document hardware mux consequences succinctly.
