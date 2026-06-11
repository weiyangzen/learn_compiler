# Research: sources/bpf-next/drivers/xen/xen-scsiback.c

Source group: `group-003521-bce6b9e597f6`
Grouped report: `Docs/researches/groups/group-003521-bce6b9e597f6_research.md`

## `sources/bpf-next/drivers/xen/xen-scsiback.c`
- Purpose: Xen paravirtual SCSI backend driver that exposes target-core-backed LUNs to Xen guests over the vscsi Xenbus/grant/event-channel protocol.
- Important symbols/config: module params `log_print_stat`, `max_buffer_pages`; core structs `vscsibk_info`, `vscsibk_pend`, `v2p_entry`, `scsiback_tport`, `scsiback_tpg`, `scsiback_nexus`; fabric ops table `scsiback_ops`; xenbus driver `scsiback_driver`.
- Request path: frontend ring requests are translated from virtual `(channel,target,lun)` to target-core portal group/LUN, guest grant pages are mapped into scatterlists, then `target_submit*` APIs execute CDBs or TMRs; completion sends Xen ring responses with translated result/sense data.
- Dependencies: Xenbus backend APIs, grant-table mapping, late-EOI IRQ handling, Xen vscsi ABI, Linux SCSI scatterlists, and LIO/target-core fabric APIs/configfs.
- Integration role: combines two subsystems: Xen transport on the frontend-facing side and target-core fabric registration/configfs on the backend-facing side. Xenstore hotplug updates the virtual-to-physical translation table.
- Memory/resource model: per-request tags come from target session tag pool; mapped grant pages are cached in `gnttab_page_cache`; outstanding replies are reference-counted via `nr_unreplied_reqs`.
- Risks: very stateful and lock-heavy; grant mapping/unmapping must stay balanced; translation entries keep target portal groups alive via krefs/counters; bad frontend segment metadata can trigger early failures; teardown waits for unreplied requests.
- Study notes: separate it into three layers when reading: Xen transport/ring handling, grant/scatterlist marshalling, and target-core/configfs fabric logic.
