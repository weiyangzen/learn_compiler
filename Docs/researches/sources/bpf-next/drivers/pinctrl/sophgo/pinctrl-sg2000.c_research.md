# Research: sources/bpf-next/drivers/pinctrl/sophgo/pinctrl-sg2000.c

Source group: `group-003058-a1fcb5694e2f`
Grouped report: `Docs/researches/groups/group-003058-a1fcb5694e2f_research.md`

## `sources/bpf-next/drivers/pinctrl/sophgo/pinctrl-sg2000.c`
- Purpose: generated SG2000-specific pinctrl description, structurally matching CV1812H.
- Important symbols: `enum SG2000_POWER_DOMAIN`, `sg2000_vddio_cfg_ops`, `sg2000_pins`, `sg2000_pin_data`, `sg2000_pindata`.
- Dependencies: same shared CV18xx core and generic Sophgo probe path as CV1812H; pin IDs come from `dt-bindings/pinctrl/pinctrl-sg2000.h`.
- Integration role: supplies the SG2000-compatible string and the pin/power-domain/register tables the shared core consumes.
- Electrical behavior: pull, output-current, and Schmitt mappings are the same shape and values as CV1812H in the visible code.
- Risks: behavior is almost entirely table-driven, so copy-generation mistakes would surface as bad mux/conf offsets rather than obvious logic bugs.
- Study notes: because the code is near-identical to `pinctrl-cv1812h.c`, diffing pin tables is the main way to find SG2000-specific hardware differences.
