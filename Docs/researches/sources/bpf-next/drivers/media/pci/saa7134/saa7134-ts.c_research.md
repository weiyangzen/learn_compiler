# Research: sources/bpf-next/drivers/media/pci/saa7134/saa7134-ts.c

Source group: `group-002172-c2650d4de884`
Grouped report: `Docs/researches/groups/group-002172-c2650d4de884_research.md`

## `sources/bpf-next/drivers/media/pci/saa7134/saa7134-ts.c`
- Purpose: common transport-stream DMA support and vb2 queue operations shared by DVB and MPEG-encoder backends.
- Important symbols/config: `ts_debug`, `buffer_activate()`, exported `saa7134_ts_*` queue helpers, `saa7134_ts_init_hw/start/stop`, module params `tsbufs` and `ts_nr_packets`, and `saa7134_irq_ts_done()`.
- Dependencies: vb2 SG DMA, core pagetable/buffer helpers, board TS metadata (`ts_type`, `ts_force_val`), DMA channel 5, and the core timeout/reset path.
- Integration role: `dvb.c` and `empress.c` reuse `saa7134_ts_qops` or the lower-level helpers; `dev->ts_q` is the shared DMA queue object, and IRQ completion from the core advances it field-by-field.
- Risks: planar video capture and TS share DMA resources, so `start_streaming()` rejects TS when planar video is busy; queue init allocates pagetables without visible error handling here; field/RA2 status interpretation is hardware-specific and easy to break.
- Study notes: `buffer_activate()` sets alternating BA1/BA2 addresses based on `dev->ts_field`; `saa7134_ts_start()` is the hardware programming point, while vb2 helpers mostly validate sizes and build pagetables.
