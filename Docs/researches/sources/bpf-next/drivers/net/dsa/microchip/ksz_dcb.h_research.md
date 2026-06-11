# Research: sources/bpf-next/drivers/net/dsa/microchip/ksz_dcb.h

Source group: `group-002368-79217ac5eda6`
Grouped report: `Docs/researches/groups/group-002368-79217ac5eda6_research.md`

## `sources/bpf-next/drivers/net/dsa/microchip/ksz_dcb.h`
Small public internal header for DCB helpers used by the common switch code.

Important symbols/configuration:
- Declares DCB operations for default priority, DSCP priority, apptrust, and init paths.
- Includes `ksz_common.h`, so it is coupled to the common device model.

Dependencies/integration:
- Consumed by `ksz_common.c` to wire DCB support into `dsa_switch_ops` and probe/setup flows.
- Backed entirely by `ksz_dcb.c`.

Risks:
- Prototype surface is straightforward; main risk is signature drift versus `ksz_dcb.c` or DSA callback expectations.

Study notes:
- This header is only an interface shim; the actual policy and register handling live in `ksz_dcb.c`.
