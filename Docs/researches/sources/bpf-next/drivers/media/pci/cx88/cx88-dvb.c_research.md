# Research: sources/bpf-next/drivers/media/pci/cx88/cx88-dvb.c

Source group: `group-002162-0f0fb74e9c77`
Grouped report: `Docs/researches/groups/group-002162-0f0fb74e9c77_research.md`

## `sources/bpf-next/drivers/media/pci/cx88/cx88-dvb.c`
- Purpose: DVB/ATSC transport-stream driver for cx2388x cards using the shared MPEG function.
- Important symbols: vb2 queue ops for TS buffers; bus arbitration `cx88_dvb_bus_ctrl`; I2C-gate helper `cx88_dvb_gate_ctrl`; many frontend/tuner config structs; tuner attach helpers `attach_xc3028`, `attach_xc4000`; frontend allocation `cx8802_alloc_frontends`; board-specific attach matrix `dvb_register`; `cx8802_dvb_driver` plus acquire/release callbacks for shared-hardware boards.
- Dependencies: shared `cx88` core and `cx8802` transport layer, `vb2_dvb`, a large set of frontend/tuner drivers (`mt352`, `zl10353`, `cx22702`, `lgdt330x`, `cx24123`, `cx24116`, `ds3000`, etc.), optional VP3054 secondary I2C bus, and board-specific tuner callbacks from `cx88-cards.c`.
- Integration role: function-2 digital-TV path. It sets up TS DMA buffers, attaches the correct demod/tuner stack per `boardnr`, and coordinates shared bus/hardware access with other MPEG-side users such as blackbird.
- Risks: highly board-specific attach logic with extensive GPIO/reset ordering; `dvb_buf_tscnt` affects both packet count and buffer count globally; multi-frontend boards rely on gate control and `active_fe_id` for safe bus switching; attach failures can leave only partially initialized hardware state.
- Study notes: trace one board at a time through `dvb_register()` and then through `cx8802_dvb_advise_acquire()`. The key concepts are TS buffer setup, demod/tuner attachment, and bus arbitration on hybrid boards.
