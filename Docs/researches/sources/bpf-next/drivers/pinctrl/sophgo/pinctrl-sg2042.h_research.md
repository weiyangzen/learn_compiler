# Research: sources/bpf-next/drivers/pinctrl/sophgo/pinctrl-sg2042.h

Source group: `group-003058-a1fcb5694e2f`
Grouped report: `Docs/researches/groups/group-003058-a1fcb5694e2f_research.md`

## `sources/bpf-next/drivers/pinctrl/sophgo/pinctrl-sg2042.h`
- Purpose: SG2042-specific metadata header for the shared ops/data tables.
- Important symbols: `PIN_FLAG_WRITE_HIGH`, `PIN_FLAG_ONLY_ONE_PULL`, `PIN_FLAG_NO_PINMUX`, `PIN_FLAG_NO_OEX_EN`, `struct sg2042_pin`, `SG2042_GENERAL_PIN`.
- Dependencies: builds on `struct sophgo_pin` from `pinctrl-sophgo.h`; consumed by `pinctrl-sg2042.c`, `pinctrl-sg2044.c`, and `pinctrl-sg2042-ops.c`.
- Integration role: keeps the SG2042 family simple: each pin is just a generic Sophgo pin plus a register offset, with behavior controlled by flags.
- Risks: `PIN_FLAG_IS_ETH` is defined but unused in the visible code, which suggests either reserved future use or dead metadata.
- Study notes: `sophgo_to_sg2042_pin()` is the core cast used by SG2042 ops; no power-domain state is stored here.
