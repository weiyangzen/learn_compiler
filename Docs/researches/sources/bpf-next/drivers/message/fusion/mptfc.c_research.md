# Research: sources/bpf-next/drivers/message/fusion/mptfc.c

Source group: `group-002282-702d2dff452a`
Grouped report: `Docs/researches/groups/group-002282-702d2dff452a_research.md`

## `sources/bpf-next/drivers/message/fusion/mptfc.c`
- Fibre Channel SCSI host driver for Fusion MPT adapters. It binds supported FC PCI IDs, registers a SCSI host plus FC transport attributes, discovers remote ports from FC config pages, and routes I/O/recovery through common MPT SCSI helpers.
- Important symbols/configuration: module params `mptfc_dev_loss_tmo` and `max_lun`; callback contexts `mptfcDoneCtx`, `mptfcTaskCtx`, `mptfcInternalCtx`; `mptfc_driver_template` defines SCSI behavior; `mptfc_transport_functions` populates FC sysfs attributes; `mptfc_pci_table` is the supported hardware list.
- Key logic: `mptfc_probe()` calls `mpt_attach()`, allocates `Scsi_Host`, sizes SG capacity from adapter frame/chain limits, allocates `ScsiLookup`, fetches FC port pages, and schedules an ordered workqueue scan. `mptfc_GetFcPortPage0/1()` and `mptfc_WriteFcPortPage1()` wrap FC config pages. `mptfc_GetFcDevPage0()` iterates FC device pages, normalizes endianness, sorts devices, and feeds `mptfc_register_dev()`, which creates/updates `fc_rport` objects and links them to `VirtTarget`.
- Dependencies: uses `mptbase.h` plus the unseen `mptscsih.h` helper layer for generic MPT SCSI operations (`qcmd`, abort/reset handlers, reset/event integration). It also depends on the kernel FC transport (`scsi_transport_fc.h`) and SCSI midlayer.
- Integration role: this is the FC initiator personality atop the common adapter core. It consumes base-driver callbacks/events/resets, publishes FC transport state, and converts FC device pages into Linux remote-port and SCSI-target objects.
- Risks: discovery and error recovery are asynchronous and stateful. `mptfc_block_error_handler()` can sleep for up to 40 seconds waiting for a remote port or adapter to recover. The code assumes one `Scsi_Host` while some comments acknowledge multiple ports. FC page reads normalize endianness manually and poll firmware discovery state, so subtle field/layout mistakes would be hard to catch. Rport lifetime, workqueue scans, and reset-time deletion/re-registration are tightly coupled and worth tracing carefully during fault scenarios.
