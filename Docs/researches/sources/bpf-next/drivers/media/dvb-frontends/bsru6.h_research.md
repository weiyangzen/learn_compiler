# Research: sources/bpf-next/drivers/media/dvb-frontends/bsru6.h

Source group: `group-002107-d38330f147a0`
Grouped report: `Docs/researches/groups/group-002107-d38330f147a0_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/bsru6.h`
- Purpose: ALPS BSRU6 DVB-S board support header, similar style to `bsbe1.h`.
- Important symbols/config:
  - `alps_bsru6_inittab[]` is another STV0299 init script with threshold and lock-tuning values.
  - `alps_bsru6_set_symbol_rate()` mirrors the BSBE1 symbol-rate bucketing logic.
  - `alps_bsru6_tuner_set_params()` computes a rounded divider, selects a band byte, and writes to tuner I2C address `0x61`.
  - `alps_bsru6_config` additionally sets `lock_output` and `volt13_op0_op1`.
- Dependencies: same STV0299-style environment as other board headers.
- Integration role: static per-board configuration and tuner callback bundle for inclusion by higher-level card drivers.
- Risks:
  - Same gate-control asymmetry as `bsbe1.h`: gate is opened but not explicitly closed here.
  - Uses hard-coded frequency threshold `1530000` to switch tuner byte `buf[3]`.
- Study notes: compare with `bsbe1.h` to see how board variants share structure but differ in init tables and tuner control bytes.
