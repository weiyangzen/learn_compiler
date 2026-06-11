# Research: sources/bpf-next/drivers/media/dvb-frontends/ascot2e.h

Source group: `group-002106-f2788ee1dbd3`
Grouped report: `Docs/researches/groups/group-002106-f2788ee1dbd3_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/ascot2e.h`
- Purpose: public attach/config header for ASCOT2E.
- Important symbols: `struct ascot2e_config`, `ascot2e_attach()`, stubbed-out inline attach when Kconfig disables the driver.
- Dependencies: DVB frontend and I2C headers.
- Integration role: parent demod/board code passes I2C address, xtal frequency, and optional active-tuner callback.
- Risks: header documents `xtal_freq_mhz`, but visible implementation does not honor it.
- Study notes: the attach API mutates an already-existing frontend rather than returning a new standalone frontend.
