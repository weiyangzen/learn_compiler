# Research: sources/bpf-next/drivers/misc/mei/platform-vsc.c

Source group: `group-002308-daba3d22370e`
Grouped report: `Docs/researches/groups/group-002308-daba3d22370e_research.md`

## `sources/bpf-next/drivers/misc/mei/platform-vsc.c`
- Purpose: platform-device MEI transport layered over Intel Visual Sensing Controller transport (`vsc_tp`), effectively adapting VSC messages into the generic MEI hardware-ops model.
- Important symbols: private `struct mei_vsc_hw`, `mei_vsc_hw_ops`, `mei_vsc_event_cb()`, `mei_vsc_probe()/remove()`, MEI buffer limits `MEI_VSC_MAX_MSG_SIZE`.
- Dependencies: `mei_dev.h`, `vsc-tp.h`, platform devices, PM runtime, polling helpers, unaligned access helpers.
- Integration role: allocates a `mei_device` plus inline hardware tail, registers a VSC transport event callback, exposes VSC as a MEI instance with custom read/write/reset/interrupt ops, and lets MEI core reuse its normal IRQ/read/write dispatch paths.
- Protocol details: host startup polls `mei_vsc_read_helper()` until firmware becomes readable; transmit prepends `struct mei_msg_hdr`; receive caches one full VSC packet in `rx_buf` and serves header/body back through `read_hdr`/`read`.
- Risks: `mei_vsc_write()` increments `write_lock_cnt` before transfer and decrements with `atomic_dec_if_positive()`, so balance depends on no underflow bugs; `mei_vsc_read_slots()` strictly requires MEI header length to match VSC payload size; event callback skips processing during reset/init states and schedules core reset on unexpected read errors.
- Study notes: this file is a concrete example of implementing `struct mei_hw_ops` without PCI/MMIO hardware.
