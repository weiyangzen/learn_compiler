# Research: sources/bpf-next/sound/pci/ctxfi/cthw20k2.c

Source group: `group-004243-c7f14ae2ca92`
Grouped report: `Docs/researches/groups/group-004243-c7f14ae2ca92_research.md`

## `sources/bpf-next/sound/pci/ctxfi/cthw20k2.c`
- Purpose: core EMU20K2 hardware backend for `ctxfi`; fills a large `struct hw` vtable (`ct20k2_preset`) with chip register programming, PCI/MMIO lifecycle, IRQ, timer, SRC/AMIXER/DAIO resource accessors, GPIO/I2C codec control, and suspend/resume hooks.
- Important symbols/config: `struct hw20k2`; many register field masks (`SRCCTL_*`, `ATXCTL_*`, `PLLCTL_*`, etc.); control-block structs for SRC, AMIXER, DAIO, managers; `hw_card_init()`, `hw_daio_init()`, `hw_trn_init()`, `hw_pll_init()`, `hw_dac_init()`, `hw_adc_init()`, `ct_20k2_interrupt()`, `create_20k2_hw_obj()`.
- Dependencies/integration: depends on `cthardware.h`, `ct20k2reg.h`, Linux PCI/IO/IRQ APIs, and higher-level managers that call the vtable methods in `ctsrc.c`, `ctresource.c`, `cttimer.c`, mixer/PCM setup. It is the ABI-critical layer translating generic resource operations into exact MMIO register sequences.
- Risks/study notes: heavy magic numbers and model-specific branches (`CTSB1270`, `CTOK0010`); several busy-wait loops and timing-sensitive `mdelay/msleep/usleep_range`; comments note possible mismatches with channel counts/spec; I2C init/uninit paths are easy to break because they manage chip lock state and codec reset sequencing.
