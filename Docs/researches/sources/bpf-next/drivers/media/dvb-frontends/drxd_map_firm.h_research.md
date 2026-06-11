# Research: sources/bpf-next/drivers/media/dvb-frontends/drxd_map_firm.h

Source group: `group-002114-af91b18f7b27`
Grouped report: `Docs/researches/groups/group-002114-af91b18f7b27_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/drxd_map_firm.h`
Purpose: reduced register map and bitfield header for the DRX3973D/related DRXD firmware interface. It defines the numeric addresses and masks used by both the firmware tables and the runtime driver.

Important symbols/configuration:
- Covers major blocks for both A and B silicon namespaces:
  - `HI_*`, `SC_*`, `FE_*`, `FT_*`, `CP_*`, `CE_*`, `EQ_*`, `EC_*`, `CC_*`, `LC_*`
  - mirrored `B_*` variants for B1 devices
- Defines command values and masks, e.g.:
  - `HI_RA_RAM_SRV_CMD_*`
  - `SC_RA_RAM_OP_PARAM_*`, `SC_RA_RAM_OP_AUTO_*`
  - lock bits `SC_RA_RAM_LOCK_*`
  - many FE AGC bitfields and OC output-control masks
- Includes reset/default `__PRE` values used to restore diversity-related registers.

Dependencies:
- Included by `drxd_firm.h`, then used transitively by both `drxd_firm.c` and `drxd_hard.c`.

Integration role:
- This file is effectively the hardware ABI for the driver subset.
- Runtime code reads/writes these numeric addresses directly; firmware tables encode them into byte streams.

Risks:
- The header intentionally omits most original definitions; if new runtime code needs missing registers, it must restore them carefully.
- A/B namespaces are easy to mix up because many symbols differ only by `B_` prefix.
- Some values are critical defaults (`__PRE`) and some are control masks; misuse would be hard to detect at compile time.

Study notes:
- The comment explains this was shrunk from a much larger generated/register-assembler dump.
- Good entry points for understanding runtime behavior are the `SC_*`, `FE_AG_*`, and `EC_OC_*` groups, since most control flow touches them.
