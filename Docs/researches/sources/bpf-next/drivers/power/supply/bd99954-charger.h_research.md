# Research: sources/bpf-next/drivers/power/supply/bd99954-charger.h

Source group: `group-003102-7b587416f1f9`
Grouped report: `Docs/researches/groups/group-003102-7b587416f1f9_research.md`

## `sources/bpf-next/drivers/power/supply/bd99954-charger.h`
- Purpose: register/bitfield definition header for the BD99954 charger driver; it is effectively the hardware ABI map used by the `.c` file.
- Important symbols/configuration: defines chip IDs, register addresses, interrupt bit masks, charger-state enums, temperature status enums, the large `enum bd9995x_fields`, and `bd9995x_reg_fields[]`, which maps each logical field ID to a concrete register bit range for `regmap_field` access.
- Dependencies: only `linux/regmap.h`; consumed directly by `bd99954-charger.c` for every register read/write and interrupt-mask operation.
- Integration role: this header is the source of truth for paged-register symbolic names and field selectors, enabling the implementation file to stay mostly field-oriented instead of manually masking register values.
- Risks/study notes: because the driver allocates a `regmap_field` for every entry in `bd9995x_reg_fields[]`, any copy/paste error here becomes a runtime logic bug everywhere; this file deserves close review first when investigating unexpected charger behavior or interrupt handling.
