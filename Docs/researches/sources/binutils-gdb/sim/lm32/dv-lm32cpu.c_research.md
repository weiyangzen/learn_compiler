# Research: sources/binutils-gdb/sim/lm32/dv-lm32cpu.c

Source group: `group-000619-fd996f31d0fb`
Grouped report: `Docs/researches/groups/group-000619-fd996f31d0fb_research.md`

## `sources/binutils-gdb/sim/lm32/dv-lm32cpu.c`
Purpose: handwritten LM32 CPU device model for simulator hardware wiring, specifically interrupt input handling.

Important symbols/configuration: 32 input ports `int0`..`int31`; `lm32cpu_finish` installs ports and event callback; `lm32cpu_port_event` latches external interrupts into CSR `IP`; `deliver_lm32cpu_interrupt` checks `IE`, `IM`, and `IP`, saves PC to GPR 30, jumps to `EBA + LM32_EID_INTERRUPT * 32`, and updates `IE`.

Dependencies: `hw-main.h`, `sim-main.h`, LM32 CSR/exception constants, and CPU accessor wrappers from generated code.

Integration role: bridges external interrupt-producing devices to architectural interrupt state and exception delivery.

Risks: uses a global static `s_ui_ExtIntrs`, so interrupt state is not instance-local; logic hardcodes CPU 0; polling is explicitly noted as inefficient because it reschedules until interrupts clear; deasserting a port only clears the external bitmap, not the CSR `IP` bit.

Study notes: interrupt servicing happens via queued hw events so it occurs after the current instruction completes. The exception path is visible and simple: save PC, vector through `EBA`, clear/stack IE via a literal `0x2`.
