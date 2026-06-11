# Research: sources/bpf-next/drivers/media/pci/pt1/pt1.c

Source group: `group-002170-5a782bb34b80`
Grouped report: `Docs/researches/groups/group-002170-5a782bb34b80_research.md`

## `sources/bpf-next/drivers/media/pci/pt1/pt1.c`
- Purpose: complete PT1/PT2 PCI driver implementing register programming, custom DMA table/buffer scheme, custom I2C sequencer, frontend/tuner attachment, feed polling thread, and suspend/resume.
- Important symbols/config: page/table DMA formats (`pt1_buffer_page`, `pt1_table_page`), stream count `PT1_NR_ADAPS`, per-adapter wrapper `struct pt1_adapter`, demod init tables for 20/25 MHz, register helpers (`pt1_*`), polling/filter path (`pt1_thread()`, `pt1_filter()`), custom I2C command emitter (`pt1_i2c_*`), and frontend power wrappers (`pt1_set_voltage()`, `pt1_sleep()`, `pt1_wakeup()`).
- Dependencies/integration: depends on TC90522, QM1D1B0004, DVB PLL, DVB demux/dev APIs, and PCI DMA. Probe performs low-level board sync/unlock/reset, builds DMA table chains, registers a software I2C adapter, then probes frontends.
- Risks/study notes: transport parsing reconstructs 188-byte TS packets from 32-bit “upackets” and logs stream-counter discontinuities; I2C master only supports write and write-then-read up to 4 read bytes; power/reset sequencing is tightly board-specific and duplicated in resume.
