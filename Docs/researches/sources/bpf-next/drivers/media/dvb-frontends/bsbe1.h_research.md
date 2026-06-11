# Research: sources/bpf-next/drivers/media/dvb-frontends/bsbe1.h

Source group: `group-002107-d38330f147a0`
Grouped report: `Docs/researches/groups/group-002107-d38330f147a0_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/bsbe1.h`
- Purpose: ALPS BSBE1 DVB-S board support header for an STV0299-based frontend.
- Important symbols/config:
  - `alps_bsbe1_inittab[]` initializes the demod and DiSEqC/LNB-related settings.
  - `alps_bsbe1_set_symbol_rate()` chooses clocking registers based on symbol-rate bands and writes ratio bytes.
  - `alps_bsbe1_tuner_set_params()` programs tuner PLL bytes over I2C address `0x61`.
  - `alps_bsbe1_config` wires the STV0299 config, including `invert`, `mclk`, and symbol-rate callback.
- Dependencies: implicitly depends on STV0299 APIs (`stv0299_writereg`) and DVB frontend/tuner ops from the including compilation unit.
- Integration role: header-only board glue combining demod init data plus tuner programming.
- Risks:
  - `alps_bsbe1_tuner_set_params()` opens the I2C gate but never explicitly closes it on success.
  - Tuner math is fixed to a specific RF range and divider scheme; no abstraction for variant tuners.
- Study notes: useful as an example of old DVB header-includes-code style where small board drivers were encoded as static helpers.
