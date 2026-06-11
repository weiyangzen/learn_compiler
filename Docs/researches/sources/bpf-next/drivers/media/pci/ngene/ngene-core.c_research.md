# Research: sources/bpf-next/drivers/media/pci/ngene/ngene-core.c

Source group: `group-002170-5a782bb34b80`
Grouped report: `Docs/researches/groups/group-002170-5a782bb34b80_research.md`

## `sources/bpf-next/drivers/media/pci/ngene/ngene-core.c`
- Purpose: core nGene bridge implementation covering interrupts, firmware command transport, stream control, DMA/ring-buffer allocation, PCI startup/shutdown, and DVB channel lifecycle.
- Important symbols/config: module params `one_adapter`, `shutdown_workaround`, `debug`; MMIO helper macros; work handlers `event_bh_work` and `demux_bh_work`; firmware command path (`ngene_command*`); stream setup tables (`TSFeatureDecoderSetup`, `I2SConfiguration`, `ITUDecoderSetup`); buffer allocators (`AllocCommonBuffers()`, `AllocateRingBuffers()`); probe/remove hooks.
- Dependencies/integration: central hub for `ngene.h` structures, `ngene_i2c_init()`, DVB helpers in `ngene-dvb.c`, board metadata in `ngene-cards.c`, and optional CI attachment through `cxd_attach()`.
- Risks/study notes: command completion relies on shared-memory doorbells plus IRQ wakeups, so firmware/interrupt mismatches are high-impact; buffer ownership and state transitions (`State`, `HWState`, `nextBuffer`) are concurrency-sensitive; several failure paths intentionally continue or downgrade errors, especially in firmware/MSI handling.
