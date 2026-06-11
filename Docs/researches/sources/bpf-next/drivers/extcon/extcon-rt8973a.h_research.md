# Research: sources/bpf-next/drivers/extcon/extcon-rt8973a.h

Source group: `group-001285-4b70837d856e`
Grouped report: `Docs/researches/groups/group-001285-4b70837d856e_research.md`

## `sources/bpf-next/drivers/extcon/extcon-rt8973a.h`
Purpose: local hardware-definition header for RT8973A MUIC register addresses, bitfields, switch encodings, and interrupt numbers used by `extcon-rt8973a.c`.

Important symbols/configuration:
- `enum rt8973A_reg` enumerates the device’s register map up to `RT8973A_REG_END`.
- Macros define device ID fields, CONTROL1 bits, ADC masks, DEV1/DEV2 cable-identification bits, MANUAL_SW1/2 switch encodings, reset bit, and IRQ masks.
- `enum rt8973a_irq` defines logical interrupt indices used by regmap-IRQ setup.

Dependencies/integration:
- This header is private to the driver and provides the ABI between the C file and the chip register layout.
- Switch macros like `DM_DP_SWITCH_USB`/`UART` are consumed directly by the driver’s manual path programming.

Risks:
- There is visible naming inconsistency: many interrupt-mask macros use `RT9873A_...` instead of `RT8973A_...`; the `.c` file mostly uses the correctly named later `RT8973A_INT*` masks, so these earlier `RT9873A_*` definitions look unused and error-prone.
- No compile-time guard enforces consistency between enum order and regmap IRQ table order.

Study notes:
- The header shows why the C driver must read both ADC and DEV1/DEV2: open/ground ADC values are overloaded and need device-type bits for refinement.
- Manual switch encoding is packed into shared DP/DM bitfields, so `DM_DP_SWITCH_*` macros are pre-shifted values, not raw selectors.
