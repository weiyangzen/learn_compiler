# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_vf.c

Source group: `group-001835-6f3fc121af5a`
Grouped report: `Docs/researches/groups/group-001835-6f3fc121af5a_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_vf.c`
- Purpose: VF-side SR-IOV control plane. It resets/handshakes with GuC, negotiates PF relay ABI, queries config/runtime state, virtualizes inaccessible register reads, and handles post-migration recovery.
- Important symbols: `xe_gt_sriov_vf_bootstrap()`, `xe_gt_sriov_vf_query_config()`, `xe_gt_sriov_vf_connect()`, `xe_gt_sriov_vf_query_runtime()`, `xe_gt_sriov_vf_read32()`, `xe_gt_sriov_vf_migrated_event_handler()`, migration worker `vf_post_migration_recovery()`.
- Dependencies/integration: uses GuC MMIO request/reply ABI, GuC relay to PF, tile-level GGTT/LMEM storage, GGTT node shifting, default LRC/HWSP rebasing, CCS rebasing, GuC CT/submit restart logic, memirq for early migrated-event detection.
- Risks: version negotiation is strict about major compatibility and disallows GuC interface changes after first bootstrap; config re-query after migration treats resource reassignment as `-EREMCHG`; migration recovery is multi-stage and wedges the device on failure; several guarantees rely on memirq visibility semantics called out explicitly in comments.
- Study notes: there are two separate handshakes: VF<->GuC ABI and VF<->PF relay ABI. Post-migration recovery is the most complex path: shutdown, `RESFIX_START`, local fixups, `RESFIX_DONE`, rearm/kickstart, with media/primary GT ordering on shared workqueue platforms.
