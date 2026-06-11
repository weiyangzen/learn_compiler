# Research: sources/bpf-next/drivers/media/dvb-frontends/drxd.h

Source group: `group-002114-af91b18f7b27`
Grouped report: `Docs/researches/groups/group-002114-af91b18f7b27_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/drxd.h`
Purpose: public configuration/attach header for the Micronas DRXD DVB-T demodulator driver. It exposes the board-specific configuration contract used by the implementation in `drxd_hard.c`.

Important symbols/configuration:
- `struct drxd_config` carries bus/topology and clocking details:
  - `pll_address`, `pll_type` with supported constants `DRXD_PLL_NONE`, `DRXD_PLL_DTT7520X`, `DRXD_PLL_MT3X0823`
  - `clock`, `IF`, `insert_rs_byte`
  - `demod_address`, `demoda_address`, `demod_revision`
  - `disable_i2c_gate_ctrl` to avoid wedging the bus when tuner is not behind the demod’s I2C gate
  - `osc_deviation` callback for reading/updating oscillator deviation in ppm-like units
- `drxd_attach(...)` is the single exported constructor. The `#if IS_REACHABLE(CONFIG_DVB_DRXD)` stub logs and returns `NULL` when disabled in Kconfig.

Dependencies:
- Linux types/I2C headers
- `struct dvb_frontend`/`struct device` are referenced through the attach prototype, so callers integrate it into the DVB frontend stack.

Integration role:
- This is the ABI surface for board drivers instantiating the demod.
- The callback and gate-control fields directly influence runtime calibration and tuner access paths in `drxd_hard.c`.

Risks:
- Misstating `disable_i2c_gate_ctrl` can wedge the shared I2C bus.
- Wrong `clock`/`IF`/address values would misconfigure low-level register programming and firmware startup.
- The `osc_deviation` callback contract is implicit; no units or error semantics are documented here.

Study notes:
- `demoda_address` and `demod_revision` are present in config but not visible in this subset’s implementation path.
- The header is intentionally thin; most behavior is encoded in firmware tables and register programming elsewhere.
