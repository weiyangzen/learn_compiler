# Research: sources/bpf-next/drivers/comedi/drivers/addi_apci_1500.c

Source group: `group-001200-ce7a3177c5a4`
Grouped report: `Docs/researches/groups/group-001200-ce7a3177c5a4_research.md`

## `sources/bpf-next/drivers/comedi/drivers/addi_apci_1500.c`
- Purpose: driver for APCI-1500 boards exposing digital inputs with pattern-trigger interrupts, digital outputs, and 3 Z8536-based counter/timer/watchdog channels.
- Key symbols: Z8536 access/reset helpers (`z8536_read/write/reset`), interrupt flow `apci1500_interrupt()`, async DI trigger configuration `apci1500_di_cfg_trig()`, start trigger `apci1500_di_inttrig_start()`, timer control via `apci1500_timer_insn_config()/read()/write()`.
- Dependencies: COMEDI PCI core, AMCC S5933 interrupt bridge, Z8536 register definitions, COMEDI DIO helper `comedi_dio_update_state()`.
- Integration role: `auto_attach` builds 3 subdevices: DI (optionally async with IRQ), DO, and timer/watchdog. Pattern-detection logic is programmed through `INSN_CONFIG_DIGITAL_TRIG` before async command start.
- Risks:
  - Trigger semantics are board-specific and dense: `start_arg` encodes AND/OR mode combinations for ports A/B.
  - Counter/timer emulation maps Z8536 features onto 8254-style modes; that translation is partial and may be subtle.
  - Internal diagnostic bits share Port B; IRQ status mixes digital events with voltage/short-circuit faults.
