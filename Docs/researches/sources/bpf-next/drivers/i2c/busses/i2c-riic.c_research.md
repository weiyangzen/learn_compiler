# Research: sources/bpf-next/drivers/i2c/busses/i2c-riic.c

Source group: `group-001914-c8ead56650f4`
Grouped report: `Docs/researches/groups/group-001914-c8ead56650f4_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-riic.c`
- Purpose/integration: Renesas RIIC controller driver implementing a chained-interrupt state machine around `TIE/TEIE/RIE/STOP/NAK`, exposed as a standard `i2c_adapter` with runtime PM autosuspend and system suspend/resume handling.
- Important symbols/config: `struct riic_dev` tracks current message/completion/error; register layout is abstracted through `struct riic_of_data` and per-SoC `regs`/`irqs` tables, so the same logic supports RZ/A, RZ/V2H, and RZ/T2H variants; `riic_init_hw()` computes bus timing from `i2c_timings` plus `fast_mode_plus` capability.
- Risks/study notes: transfer correctness depends on ISR choreography (`riic_tdre_isr`, `riic_rdrf_isr`, `riic_tend_isr`, `riic_stop_isr`) and careful ACK/NACK timing via `ICMR3_ACKBT`; combined EEI interrupt handling on RZ/T2H changes event routing; there is no slave mode here, and timeout/error recovery is mostly “complete current message and stop”.
