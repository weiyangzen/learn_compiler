# Research: sources/bpf-next/drivers/media/rc/ene_ir.c

Source group: `group-002229-86663a9ba239`
Grouped report: `Docs/researches/groups/group-002229-86663a9ba239_research.md`

## `sources/bpf-next/drivers/media/rc/ene_ir.c`
- Purpose: PNP driver for ENE KB3926 CIR hardware with receive, optional learning mode, carrier reporting, and transmit support.
- Important symbols: register access helpers, hardware detection/buffer setup, RX/TX engine control, `ene_isr`, `ene_transmit`, and PM hooks.
- Dependencies: PNP resources, port I/O, IRQs, rc-core raw mode, completion/timer primitives, and hardware constants from `ene_ir.h`.
- Integration role: directly drives an EC-style CIR block, exposing either receiver-only or transceiver capabilities depending on firmware/hardware feature bits.
- Risks: extensive hardware variation handling; extra-buffer discovery must validate firmware-provided addresses/lengths; `txsim` can force TX paths on unsupported hardware and is explicitly marked dangerous.
- Study notes: receive path supports two fundamentally different inputs: normal CIR engine or “fan input” sampling; learning/carrier-detect mode flips which GPIO path is used.
