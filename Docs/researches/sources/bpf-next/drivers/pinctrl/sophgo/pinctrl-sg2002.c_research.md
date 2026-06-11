# Research: sources/bpf-next/drivers/pinctrl/sophgo/pinctrl-sg2002.c

Source group: `group-003058-a1fcb5694e2f`
Grouped report: `Docs/researches/groups/group-003058-a1fcb5694e2f_research.md`

## `sources/bpf-next/drivers/pinctrl/sophgo/pinctrl-sg2002.c`
- Purpose: generated SG2002-specific pinctrl description for a smaller/different pinout than CV1812H/SG2000.
- Important symbols: `enum SG2002_POWER_DOMAIN`, `sg2002_vddio_cfg_ops`, `sg2002_pins`, `sg2002_pin_data`, `sg2002_pindata`.
- Dependencies: reuses `cv1800_cfg_ops` and shared Sophgo registration; pin IDs come from `dt-bindings/pinctrl/pinctrl-sg2002.h`.
- Integration role: maps SG2002 pads into five power domains, notably combining SD0/eMMC into `VDDIO_SD0_EMMC` and grouping USB/PLL/ETH into `VDD18A_USB_PLL_ETH`.
- Key behavior: voltage-dependent pull/drive/Schmitt lookup logic is the same as other CV18xx-family drivers, but fewer pins and different domain assignments change how `power-source` constraints apply.
- Risks: shared-domain coupling is tighter here; one DT group can lock a combined domain’s voltage and cause later groups on the same domain to fail validation.
- Study notes: compare `sg2002_pin_data` against CV1812H to see which pins are dropped and which domains were merged.
