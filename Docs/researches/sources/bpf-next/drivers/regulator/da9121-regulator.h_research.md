# Research: sources/bpf-next/drivers/regulator/da9121-regulator.h

Source group: `group-003124-1c3f57c9e987`
Grouped report: `Docs/researches/groups/group-003124-1c3f57c9e987_research.md`

## `sources/bpf-next/drivers/regulator/da9121-regulator.h`
- Purpose: shared local header defining register map, bitfields, subtype/variant enums, and polling constants for the DA9121-family driver.
- Important symbols: `enum da9121_variant`, `enum da9121_subvariant`, all `DA9121_REG_*`/`DA9xxx_REG_*` addresses, event/status/mask bit macros, OTP device/variant constants, and polling bounds (`DA9121_DEFAULT_POLLING_PERIOD_MS`, etc.).
- Configuration relevance: this file is the ABI map between driver logic and hardware layout, including differences between channel 1 and channel 2 register banks and DA914x device IDs.
- Dependencies: pulls DT binding values from `<dt-bindings/regulator/dlg,da9121-regulator.h>` for BUCK mode/ripple-cancel semantics used by OF mapping.
- Integration role: consumed almost entirely by `da9121-regulator.c` for regmap range tables, mode mapping, IRQ/event decoding, and variant validation.
- Risks/study notes: register coverage includes some DA914x-only GPIO/ADMUX registers not used in the visible `.c`; the driver relies on these raw masks directly rather than `regmap_field`, so mask correctness is critical.
