# Research: sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_cbdr.c

Source group: `group-002453-a998e19a65d5`
Grouped report: `Docs/researches/groups/group-002453-a998e19a65d5_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_cbdr.c`
- Purpose: control buffer descriptor ring support for both legacy ENETC command rings and ENETC4 NTMP-backed rings, plus helpers for MAC filter, RFS, and RSS commands.
- Important symbols/configuration: `enetc_setup_cbdr()` allocates and enables the legacy CBDR; `enetc4_setup_cbdr()` instead builds `struct ntmp_user` state and delegates to `ntmp_init_cbdr()`; `enetc_send_cmd()` is the synchronous legacy command path with polling and cleanup; `enetc_set_mac_flt_entry()`, `enetc_set_fs_entry()`, `enetc_get/set_rss_table()` are the higher-level command wrappers; ENETC4 RSS paths are redirected to `ntmp_rsst_query_entry()` / `ntmp_rsst_update_entry()`.
- Dependencies/integration: uses register definitions and descriptor formats from `enetc_hw.h`; legacy callers include PF/VF and ethtool classifier code; ENETC4 callers use the NTMP user embedded in `struct enetc_si`.
- Risks/study notes: legacy command submission busy-waits with `udelay()` because callers may hold `rtnl_lock()`; MAC filter write path does direct unaligned casts in `enetc_set_mac_flt_entry()`, unlike the safer unaligned helpers used elsewhere; there are effectively two management planes here, and callers must pick the correct one by hardware revision.
