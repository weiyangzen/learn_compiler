# Research: sources/bpf-next/drivers/net/ethernet/intel/e1000e/manage.h

Source group: `group-002481-05a37f00bb06`
Grouped report: `Docs/researches/groups/group-002481-05a37f00bb06_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/e1000e/manage.h`
- Purpose: declarations and protocol constants for the manageability subsystem in `manage.c`.
- Important symbols/configuration:
  - Exports generic management helpers: `e1000e_check_mng_mode_generic`, `e1000e_enable_tx_pkt_filtering`, `e1000e_mng_write_dhcp_info`, `e1000e_enable_mng_pass_thru`.
  - Defines management modes `enum e1000_mng_mode`.
  - Encodes host-interface protocol constants: cookie offsets/lengths, timeout, DHCP command ID, `HICR` bits, `E1000_IAMT_SIGNATURE`, `E1000_FWSM_MODE_*`.
- Dependencies:
  - Consumed by generic management code and by device-family code that needs mode constants or helper prototypes.
- Integration role:
  - Serves as the constant table for firmware-facing ABI: cookie layout, command signaling, and management mode decoding.
- Risks:
  - These values are firmware protocol constants; changing them would break driver-firmware interoperability rather than just internal logic.
- Study notes:
  - Pair with `manage.c` and the family-specific `check_mng_mode` implementations in `ich8lan.c` to understand which firmware mode checks are generic versus chipset-specific.
