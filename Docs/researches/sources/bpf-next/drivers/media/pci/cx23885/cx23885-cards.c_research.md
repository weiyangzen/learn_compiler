# Research: sources/bpf-next/drivers/media/pci/cx23885/cx23885-cards.c

Source group: `group-002159-5a9141f4f708`
Grouped report: `Docs/researches/groups/group-002159-5a9141f4f708_research.md`

## `sources/bpf-next/drivers/media/pci/cx23885/cx23885-cards.c`
- Purpose: central board database and per-board initialization logic for cx23885-family cards, covering board IDs, EEPROM interpretation, GPIO/reset sequencing, TS-port wiring, AV-core attachment, CI/JTAG setup, tuner reset callbacks, and IR initialization.
- Important symbols: `cx23885_boards[]` board capability table; `cx23885_subids[]` PCI subsystem ID map; EEPROM helpers `hauppauge_eeprom()` and `viewcast_eeprom()`; `cx23885_gpio_setup()` with large per-board reset sequences; `cx23885_card_setup()` with TS-port defaults, AV-core probing, and NetUP FPGA firmware/JTAG init; `cx23885_ir_init()`/`cx23885_ir_fini()`; `cx23885_tuner_callback()`.
- Dependencies: extensive coupling to V4L2 subdevices, tuner/front-end modules, firmware loader, Altera/NetUP helpers, CI helpers, IR helpers, and many board-specific constants/macros.
- Integration role: this is the policy hub that turns generic cx23885 silicon support into specific product support. Almost every other source file depends indirectly on board decisions made here.
- Risks: extremely configuration-dense and hardware-specific; many GPIO sequences use hard-coded magic values and timings; feature enablement depends on both board IDs and module params like `enable_885_ir` and `netup_card_rev`; misidentification of board/subdevice data can drive the wrong reset or bus mode sequence.
- Study notes: read this in layers: static board metadata, PCI ID mapping, low-level reset/GPIO handling, then `cx23885_card_setup()` for runtime composition. This file is the best map of which parts of the rest of the driver are active on which hardware.
