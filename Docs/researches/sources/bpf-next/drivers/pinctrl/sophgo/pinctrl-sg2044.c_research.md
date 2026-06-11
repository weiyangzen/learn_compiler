# Research: sources/bpf-next/drivers/pinctrl/sophgo/pinctrl-sg2044.c

Source group: `group-003058-a1fcb5694e2f`
Grouped report: `Docs/researches/groups/group-003058-a1fcb5694e2f_research.md`

## `sources/bpf-next/drivers/pinctrl/sophgo/pinctrl-sg2044.c`
- Purpose: SG2044 SoC-specific data file reusing SG2042 operational logic.
- Important symbols: `sg2044_get_pull_up/down`, `sg2044_oc_map`, `sg2044_vddio_cfg_ops`, `sg2044_pins`, `sg2044_pin_data`, `sg2044_pindata`.
- Dependencies: depends on `sg2042_cfg_ops`/`sg2042_*_ops` and the SG2042 pin metadata header; DT IDs come from `dt-bindings/pinctrl/pinctrl-sg2044.h`.
- Integration role: adapts the SG2042 register model to a different pin set and different fixed electrical characteristics, including more PCIe/JTAG/DDR clock pins.
- Key differences from SG2042: different pull and drive-current tables, different pin inventory, and many pins use `PIN_FLAG_DEFAULT` rather than `ONLY_ONE_PULL`.
- Risks: because it reuses SG2042 ops wholesale, any semantic mismatch in register encoding between SG2042 and SG2044 would be hard to spot and would live in the data tables.
- Study notes: SG2044 also exposes strap/test pins with `NO_PINMUX` and `NO_OEX_EN`; compare its flag patterns with SG2042 to understand which pins use the alternative pull encoding.
