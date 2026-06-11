# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_dcbx.h

Source group: `group-002614-9a36e3410a52`
Grouped report: `Docs/researches/groups/group-002614-9a36e3410a52_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_dcbx.h`
- Purpose: interface/header for the DCBX subsystem, defining cached state, configuration/update structs, MIB read types, and the exported entry points used by the rest of the driver.
- Key enums and flags: `enum qed_mib_read_type` selects operational/remote/local/LLDP sources; `QED_DCBX_OVERRIDE_*` flags describe which admin fields are being modified in `struct qed_dcbx_set`.
- Important data structures: `struct qed_dcbx_app_data` holds per-protocol negotiated enable/update/priority/TC state; `struct qed_dcbx_results` aggregates those by `DCBX_MAX_PROTOCOL_TYPE`; `struct qed_dcbx_info` is the subsystem cache for LLDP, local admin, operational/remote MIBs, staged config, and parsed results.
- Integration role: `qed_dcbx_mib_update_event()` is the runtime hook for mailbox/AEN-driven MIB refresh; `qed_dcbx_set_pf_update_params()` translates parsed results into `pf_update_ramrod_data`; `qed_dcbx_get_priority_tc()` provides a small lookup service for other code.
- Dependencies: directly includes `qed.h`, `qed_hsi.h`, `qed_hw.h`, `qed_mcp.h`, and `qed_reg_addr.h`, reflecting that DCBX touches firmware shared memory, hardware registers, and PF ramrods.
- `CONFIG_DCB` guards only the admin/config APIs (`qed_dcbx_get_config_params()`, `qed_dcbx_config_params()`); basic runtime MIB handling and allocation/free remain always available.
- Risks/study notes: `DCBX_CONFIG_MAX_APP_PROTOCOL` is `4`, while other arrays are keyed by `DCBX_MAX_PROTOCOL_TYPE` or `QED_DCBX_MAX_APP_PROTOCOL` from other headers; readers should distinguish negotiated protocol result arrays from configurable APP table capacity.
