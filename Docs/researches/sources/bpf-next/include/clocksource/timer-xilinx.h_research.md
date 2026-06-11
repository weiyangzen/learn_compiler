# Research: sources/bpf-next/include/clocksource/timer-xilinx.h

Source group: `group-003713-5d494cc331bb`
Grouped report: `Docs/researches/groups/group-003713-5d494cc331bb_research.md`

## `sources/bpf-next/include/clocksource/timer-xilinx.h`
Purpose: shared register definitions and helper APIs for Xilinx AXI timer drivers. Key symbols/config: TCSR/TLR/TCR offsets, `TCSR_*` control bits, `xilinx_timer_priv`, and helpers `xilinx_timer_tlr_cycles()` / `xilinx_timer_get_period()`. Dependencies/integration: sits between regmap/clock-backed timer implementations and hardware-specific period/load calculations. Risks/study notes: the TLR helper assumes callers already validated that `cycles` fits the hardware counter width.
