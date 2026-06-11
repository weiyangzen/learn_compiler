# Research: sources/bpf-next/drivers/media/dvb-frontends/au8522_dig.c

Source group: `group-002107-d38330f147a0`
Grouped report: `Docs/researches/groups/group-002107-d38330f147a0_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/au8522_dig.c`
- Purpose: digital-side AU8522 demod driver for ATSC 8VSB and Annex B QAM64/256, exposing a `dvb_frontend` and programming the chip mostly through hard-coded register tables.
- Important symbols/config:
  - `debug`, `zv_mode` module params; `zv_mode` switches QAM256 init to a ZeeVee-compatible path.
  - `vsb_mse2snr_tab`, `qam64_mse2snr_tab`, `qam256_mse2snr_tab` map chip error metrics to SNR.
  - `au8522_set_if()`, `au8522_enable_modulation()`, `au8522_set_frontend()`, `au8522_read_status()` are the main control path.
  - `au8522_ops` advertises `SYS_ATSC` and `SYS_DVBC_ANNEX_B`.
- Dependencies: relies on `au8522.h`/`au8522_priv.h` for config/state plus shared helpers `au8522_writereg()`, `au8522_readreg()`, `au8522_init()`, `au8522_led_ctrl()`, `au8522_get_state()`.
- Integration role: sits between DVB core and tuner; drives tuner via `fe->ops.tuner_ops.set_params`, optionally opens/closes the demod I2C gate, then pushes demod register sequences and reports signal/BER/UCB metrics.
- Risks:
  - `au8522_attach()` does not stop after `au8522_get_state()` reports allocation failure case `0`; it proceeds to dereference `state`.
  - Lookup tables are threshold-based and depend on ordering; `vsb_mse2snr_tab` contains a duplicated `{43,142}` entry.
  - `zv_mode` changes timing and register space (`0x8xxx` style addresses), so behavior is board/source specific.
  - Signal strength is derived from SNR, not a hardware RSSI.
- Study notes: the file is mostly “firmware-less register scripting”; understanding mode switches means reading the static register tables and how `current_frequency/current_modulation` cache suppresses redundant retunes.
