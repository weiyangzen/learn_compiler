# Research: sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_dcbnl.c

Source group: `group-002483-4dcf9f3d49f1`
Grouped report: `Docs/researches/groups/group-002483-4dcf9f3d49f1_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_dcbnl.c`
- Purpose: Data Center Bridging netlink integration for fm10k, limited to IEEE ETS/PFC-style configuration.
- Important symbols: `fm10k_dcbnl_ieee_getets`/`setets`, `fm10k_dcbnl_ieee_getpfc`/`setpfc`, `fm10k_dcbnl_getdcbx`, `fm10k_dcbnl_setdcbx`, and installer `fm10k_dcbnl_set_ops`.
- Dependencies: DCBNL kernel APIs, `netdev_get_num_tc`, priority/TC map helpers, `fm10k_setup_tc`, `fm10k_update_rx_drop_en`, and `struct fm10k_intfc::pfc_en`.
- Integration role: exposes a constrained DCB surface: strict-priority ETS only, host-managed IEEE DCBX only, and PFC state stored in the interface struct then pushed into queue drop-enable behavior when running.
- Risks: unsupported configurations fail fast with `-EINVAL`; there is no traffic shaping or CBS support, so user space expecting richer DCB behavior must be handled by policy above this layer.
- Study notes: this module is intentionally narrow; it mainly translates between standard DCBNL structs and the driver’s limited TC/PFC controls.
