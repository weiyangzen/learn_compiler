# Research: sources/bpf-next/drivers/comedi/drivers/cb_pcidas64.c

Source group: `group-001203-fc8c8c9a8d5e`
Grouped report: `Docs/researches/groups/group-001203-fc8c8c9a8d5e_research.md`

## `sources/bpf-next/drivers/comedi/drivers/cb_pcidas64.c`
- Purpose: large Comedi PCI driver for Measurement Computing PCI-DAS 64xx/60xx/4020 families using a PLX9080 bridge; supports AI, AO, DIO/8255, calibration devices, EEPROM access, DMA-backed streaming, and board-specific timing/trigger behavior.
- Important symbols/configuration: extensive register/bitfield enums define three hardware layouts (`LAYOUT_60XX`, `LAYOUT_64XX`, `LAYOUT_4020`); `pcidas64_board` and `pcidas64_boards[]` encode per-board channel counts, ranges, FIFO geometry, AO capability, and layout. `pcidas64_private` caches register shadows, DMA rings, I2C/calibration state, and pacing state.
- Dependencies: Comedi PCI core, `comedi_8255`, PLX 9080 helpers from `plx9080.h`, Linux DMA/IRQ primitives. AI/AO command logic depends on Comedi async buffers/events and command validation helpers.
- Integration role: this is a feature-rich hardware backend. `auto_attach()` maps BARs, computes PLX local addresses, allocates coherent DMA buffers/descriptors, initializes PLX/STC state, requests IRQ, and builds 10 subdevices. Interrupt path splits AI/AO handling and bridges PLX DMA completion into Comedi buffer/event flow.
- Risks: very stateful and timing-sensitive. Multiple comments acknowledge hardware quirks and incomplete behavior: disabled hardware sample counter due to race, unsupported simultaneous AO plus external AI queue, slow bit-banged I2C with fake ACK handling, board-specific undocumented bits, and TODOs around external queue/AO conflicts. Register shadow correctness is critical because many writes are read-modify-write on cached fields under spinlock.
- Study notes: trace control through `ai_cmdtest()`/`ai_cmd()`/`handle_ai_interrupt()` and `ao_cmdtest()`/`ao_cmd()`/`handle_ao_interrupt()`. The key abstractions are queue selection (`use_internal_queue_6xxx()`), pacing setup (`check_adc_timing()`, `set_ai_pacing()`), DMA descriptor rings, and calibration paths (`caldac_write()`, `ad8402_write()`, `read_eeprom()`).
