# Research: sources/bpf-next/drivers/media/dvb-frontends/stv090x.h

Source group: `group-002125-6aa9e807e71a`
Grouped report: `Docs/researches/groups/group-002125-6aa9e807e71a_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/stv090x.h`
- Public board-integration header for the STV090x demodulator driver.
- Important symbols:
  Enums define demod instance, chip type, LDPC mode, TS output mode, clock source, I2C repeater level, and ADC range.
  `struct stv090x_config` is the main integration contract. It carries chip identity, crystal/address, TS mode/clock settings, repeater level, tuner analog parameters, DiSEqC mode, and a large tuner callback table.
  `stv090x_attach()` is the exported attach entry point when the driver is reachable.
- Dependencies:
  `media/dvb_frontend.h` and tuner-related kernel types.
  The callback surface assumes an external tuner driver implements frequency, bandwidth, gain, refclk, power-state, and status operations.
- Integration role:
  This header is what board code fills in before attaching the frontend or passing platform data to the I2C driver. The driver also writes back helper callbacks through `set_gpio` and `get_dvb_frontend`.
- Risks:
  Several configuration fields are raw integers (`u8`, `u32`) with comments describing defaults, but the header itself does not enforce valid ranges or combinations.
  Optional tuner callbacks are widely used conditionally in the `.c` file, so missing callbacks alter feature behavior rather than causing compile-time failures.
- Study notes:
  Treat `stv090x_config` as the driver ABI. To understand a board integration, map each populated callback here to the call sites in `stv090x.c`.
