# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_dcb.c

Source group: `group-002413-745d889e93ca`
Grouped report: `Docs/researches/groups/group-002413-745d889e93ca_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_dcb.c`
- Purpose: implements DCB/IEEE 802.1Qaz integration for BNXT: ETS, PFC, application priority, DSCP-to-priority mapping, DCBX mode handling, and driver-side caching of queried settings.
- Important symbols/configuration: queue/TC mapping helpers (`bnxt_queue_to_tc`, `bnxt_queue_remap`); HWRM config/query wrappers for priority-to-CoS, CoS-to-bandwidth, PFC, DCBX structured app data, and DSCP capabilities; validation path `bnxt_ets_validate()`; dcbnl ops entry points (`bnxt_dcbnl_ieee_*`, `bnxt_dcbnl_{get,set}dcbx`); top-level lifecycle `bnxt_dcb_init()` / `bnxt_dcb_free()`.
- Dependencies: only active under `CONFIG_BNXT_DCB`; integrates with Linux `dcbnl` APIs, RDMA constants (`ETH_P_IBOE`, `ROCE_V2_UDP_DPORT`), and BNXT HWRM commands. It relies on fields in `struct bnxt` such as `max_tc`, `max_lltc`, `q_info[]`, `tc_to_qidx[]`, `ieee_{ets,pfc}`, `fw_cap`, and `phy_flags`.
- Integration role: translates OS DCB configuration into firmware queue scheduling and pause behavior. It also forces queue-profile-aware remapping so PFC-enabled traffic classes land on lossless queues before pushing PFC config.
- Risks: runtime reconfiguration can close/reopen the NIC (`bnxt_queue_remap()`), so failures mid-sequence may leave partially updated policy. Firmware-version gates silently disable features (`hwrm_spec_code` checks). ETS validation avoids over-100% bandwidth and starvation but assumes visible `max_tc`/queue topology are accurate.
- Study notes: the key design is “cache if queried from firmware, push if host-managed.” Follow `bnxt_dcb_init()` to see how host-managed vs LLD-managed DCBX is decided, then `bnxt_dcbnl_ieee_setets()` / `setpfc()` for the main mutation flows.
