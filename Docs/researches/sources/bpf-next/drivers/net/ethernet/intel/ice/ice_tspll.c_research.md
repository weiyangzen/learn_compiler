# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_tspll.c

Source group: `group-002507-0be07b34f43f`
Grouped report: `Docs/researches/groups/group-002507-0be07b34f43f_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_tspll.c`
- Purpose: configures the TSPLL/CGU clocking used by PTP and SyncE-related features on supported ICE MACs.
- Important symbols/configuration: `e82x_tspll_params[]` is the main frequency programming table; `ice_tspll_cfg_e82x()` and `ice_tspll_cfg_e825c()` implement MAC-specific register sequences; `ice_tspll_init()` validates firmware-provided capabilities, disables sticky lock bits, programs TSPLL, and retries with TCXO fallback; E825C-only helpers manage bypass mux and SyncE divider programming.
- Dependencies: ICE HW register accessors (`ice_read_cgu_reg`, `ice_write_cgu_reg`), register field macros from PTP/CGU headers, `hw->func_caps.ts_func_info`, `hw->mac_type`, and link speed from `hw->port_info->phy.link_info`.
- Integration role: bridges firmware capability data and low-level CGU register programming, and exposes small operational helpers for PTP/SyncE control paths elsewhere in the driver.
- Risks: register programming order is strict; failure to lock returns `-EBUSY`; supported frequency/source combinations are intentionally narrow, especially for `ICE_MAC_GENERIC_3K_E825` and TCXO cases; fallback logic changes both source and frequency, which can mask underlying platform issues while still restoring service.
- Study notes: separate E82x and E825C flows mentally. The code is mostly a register-sequencing state machine with validation and logging around it.
