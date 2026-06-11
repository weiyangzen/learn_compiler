# Research: sources/bpf-next/drivers/extcon/extcon-sm5502.h

Source group: `group-001285-4b70837d856e`
Grouped report: `Docs/researches/groups/group-001285-4b70837d856e_research.md`

## `sources/bpf-next/drivers/extcon/extcon-sm5502.h`
Purpose: private register/bitfield header for SM5502/SM5504 MUIC family drivers.

Important symbols/configuration:
- `enum sm5502_reg` enumerates a large register map with explicit reserved slots up to `SM5502_REG_END`.
- Defines bitfields for device ID, CONTROL, interrupt masks, timing registers, device type registers, manual switch register encodings, and per-chip IRQ numbers/masks.
- Pre-shifted switch macros (`DM_DP_SWITCH_*`, `VBUSIN_SWITCH_*`) are used directly by the C driver when programming manual routing.
- Separate logical IRQ enums for SM5502 and SM5504 reflect different interrupt layouts.

Dependencies/integration:
- Consumed by `extcon-sm5502.c`; acts as the chip register ABI and compile-time source of per-variant constants.
- Encodes both identification (`DEV_TYPE1/2`) and switch-control semantics, which is why the C driver can decode cable type without consulting external tables.

Risks:
- There is a visible typo-like macro `SM5502_REG_DEV_TYPE1_AUDIO_TYPE1__MASK` with a double underscore and mismatched suffix; it may be unused but is a maintenance hazard.
- Header contains many reserved-register placeholders; accidental use of wrong enum slot would be hard to detect from code alone.

Study notes:
- The header makes clear that “open” vs “ground” ADC values are intentionally overloaded and must be paired with `DEV_TYPE1/2`.
- Timing-related defines are present but not used in visible driver code, suggesting either omitted features or future extension points.
