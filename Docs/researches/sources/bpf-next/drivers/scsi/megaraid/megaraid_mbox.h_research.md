# Research: sources/bpf-next/drivers/scsi/megaraid/megaraid_mbox.h

Source group: `group-003231-21f78ff8cfb6`
Grouped report: `Docs/researches/groups/group-003231-21f78ff8cfb6_research.md`

## `sources/bpf-next/drivers/scsi/megaraid/megaraid_mbox.h`
- Purpose: mailbox-driver-private header that binds the generic MegaRAID common layer to mailbox-specific transport structures and constants.
- Important symbols/config: version strings, supported PCI IDs/subsystem IDs, mailbox tuning constants (`MBOX_MAX_SCSI_CMDS`, `MBOX_MAX_USER_CMDS`, `MBOX_MAX_SG_SIZE`, timeout/reset values), mailbox command-control block `mbox_ccb_t`, mailbox-device soft state `mraid_device_t`, and MMIO/doorbell macros `RDINDOOR`, `WRINDOOR`, `RDOUTDOOR`, `WROUTDOOR`.
- Dependencies: `mega_common.h`, `mbox_defs.h`, `megaraid_ioctl.h`, DMA pools, wait queues, mutexes, MMIO accessors.
- Integration role: this header is the transport glue for `megaraid_mbox.c`; `adapter_t::raid_device` points at `mraid_device_t`, and each generic `scb_t` carries a mailbox-specific `mbox_ccb_t`.
- Risks: many fixed-size arrays are sized to controller maxima and baked into `mraid_device_t`; MMIO register offsets are hard-coded; naming overlaps with the legacy driver header (`_MEGARAID_H_`) could be confusing when both implementations are studied together.
- Study notes: `mraid_device_t` is the mailbox-driver equivalent of a per-adapter hardware context. `mbox_ccb_t` is the per-command transport payload holder.
