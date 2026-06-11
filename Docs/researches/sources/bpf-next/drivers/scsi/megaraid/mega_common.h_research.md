# Research: sources/bpf-next/drivers/scsi/megaraid/mega_common.h

Source group: `group-003231-21f78ff8cfb6`
Grouped report: `Docs/researches/groups/group-003231-21f78ff8cfb6_research.md`

## `sources/bpf-next/drivers/scsi/megaraid/mega_common.h`
- Purpose: common internal header shared by low-level MegaRAID drivers, abstracting generic SCB handling and adapter state outside a specific transport.
- Important symbols/config: generic `scb_t`, generic `adapter_t`, SCB state bits, DMA-type flags, device-map helpers/macros (`MRAID_GET_DEVICE_MAP`, `MRAID_IS_LOGICAL`), host/scsi conversion macros, debug/assert helpers, and `struct mraid_pci_blk` for DMA block bookkeeping.
- Dependencies: broad kernel/SCSI include set, DMA APIs, PCI, interrupts, block layer, lists, module params.
- Integration role: provides the base control-plane model that `megaraid_mbox.c` fills in with mailbox-specific `raid_device` and `ccb` data. It also defines the shared adapter fields consumed by the management module.
- Risks: macro-heavy device mapping hides control flow and depends on `adapter->device_ids` being initialized consistently; the generic `adapter_t` name collides conceptually with the separate legacy `adapter_t` in top-level `megaraid.h`; comments mention cache-placement intent, so field reordering is nontrivial.
- Study notes: start here to understand the common runtime model: `adapter_t` owns pools/lists/timeouts, `scb_t` is the per-command carrier, and mailbox-specific code hangs off `ccb` plus `raid_device`.
