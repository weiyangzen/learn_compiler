# Research: sources/bpf-next/drivers/net/dsa/microchip/ksz_dcb.c

Source group: `group-002368-79217ac5eda6`
Grouped report: `Docs/researches/groups/group-002368-79217ac5eda6_research.md`

## `sources/bpf-next/drivers/net/dsa/microchip/ksz_dcb.c`
Implements DCB-related priority handling: default per-port priority, global DSCP-to-priority mapping, and per-port apptrust source selection for KSZ8 and KSZ9477-class devices.

Important symbols/configuration:
- Register selectors split by family: `KSZ8_REG_PORT_1_CTRL_0`, `KSZ9477_REG_PORT_MRI_PRIO_CTRL`, `KSZ9477_REG_DIFFSERV_PRIO_MAP`, etc.
- `ksz_supported_apptrust[]` and `ksz_supported_apptrust_variants[]`: supported selectors and their fixed hardware priority ordering.
- Helper selectors `ksz_get_default_port_prio_reg`, `ksz_get_dscp_prio_reg`, `ksz_get_apptrust_map_and_reg`: normalize family-specific register layout.
- Public entry points: `ksz_port_get/set_default_prio`, `ksz_port_get/add/del_dscp_prio`, `ksz_port_get/set_apptrust`, `ksz_dcb_init_port`, `ksz_dcb_init`.

Dependencies/integration:
- Uses `ksz_common.h` accessors and chip-family predicates.
- Relies on `net/dscp.h` and `net/ieee8021q.h` helpers to translate DSCP to IEEE traffic type and traffic class.
- Called from `ksz_common.c` during switch setup and per-port setup, and exposed through DSA ops.

Risks:
- DSCP mapping is global, not per-port, so per-port API surface is backed by shared hardware state.
- Apptrust ordering is fixed by hardware; unsupported selector sets are rejected rather than emulated.
- KSZ8 families compress priorities differently from KSZ9477-class devices, so translation logic is easy to misuse if extended.

Study notes:
- The file’s main design point is “same user-facing DCB hooks, different register encodings.”
- For KSZ9xxx, note the explicit enabling of DSCP remapping to make behavior predictable instead of relying on raw DSCP bits.
