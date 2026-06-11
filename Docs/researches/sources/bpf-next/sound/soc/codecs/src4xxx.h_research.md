# Research: sources/bpf-next/sound/soc/codecs/src4xxx.h

Source group: `group-004320-4ba96806cd2c`
Grouped report: `Docs/researches/groups/group-004320-4ba96806cd2c_research.md`

## `sources/bpf-next/sound/soc/codecs/src4xxx.h`
- Purpose: register/bitfield header and exported core interface for SRC4XXX.
- Important symbols/config: power/reset bits, per-port bus-format macros, TX divider fields, receiver PLL/control registers, read-only status register constants, and prototypes for `src4xxx_probe()` plus `src4xxx_regmap_config`.
- Dependencies/integration/risks/study notes: this header is the register ABI used by both the I2C wrapper and the core. The `SRC4XXX_BUS_FMT(id)` / `SRC4XXX_BUS_CLK(id)` macros are especially central because the core uses DAI IDs as direct register selectors.
