# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_cgx.c

Source group: `group-002536-3af5a3582ba9`
Grouped report: `Docs/researches/groups/group-002536-3af5a3582ba9_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_cgx.c`
- Purpose: CGX/RPM-facing AF glue. It maps CGX LMACs to PFs, handles CGX link-change event fanout to PF mailboxes, and implements CGX-related mailbox handlers for MAC, link, stats, pause/PFC, PTP RX headers, loopback, and FEC.
- Important symbols/configuration: generated up-mailbox allocators via `MBOX_UP_CGX_MESSAGES`, PF/LMAC mapping tables (`pf2cgxlmac_map`, `cgxlmac2pf_map`), CGX event queue types/workqueue, and permission gate `is_cgx_config_permitted()`.
- Core behavior: `rvu_cgx_init()` populates CGX pdata, maps PFs to live LMACs, clears X2P reset via `mac_ops`, and registers event callbacks. `cgx_notify_pfs()` sends async link events to interested PFs over AF->PF mailbox-up channels. Mailbox handlers mostly resolve `pcifunc -> pf -> (cgx,lmac) -> mac_ops` and then call the backend implementation or exact-match NPC alternative when present.
- Dependencies/integration: depends on `rvu.h`, `cgx.h`, `lmac_common.h`, `rvu_trace.h`, and the `mac_ops` abstraction filled by CGX/RPM drivers such as `rpm.c`. PTP RX enable/disable additionally updates NPC parse behavior and MCS timestamp-header configuration.
- Risks: PF mapping assumes one PF per CGX LMAC in several helpers (`cgxlmac_to_pf()`); multi-owner scenarios would need different logic. Link-event delivery grabs `mbox_lock` and performs synchronous send/wait per PF, so slow PF response can serialize notifications. Permission checks vary between handlers (`is_pf_cgxmapped` vs `is_cgx_config_permitted`); that distinction matters because some PF/VF paths are allowed to query but not configure.
- Study notes: this file is the bridge between mailbox control plane and concrete MAC backends. Read it together with `rpm.c` to understand how AF-visible operations reach hardware.
