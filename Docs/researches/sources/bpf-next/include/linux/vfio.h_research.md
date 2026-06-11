# Research: sources/bpf-next/include/linux/vfio.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/vfio.h`
Purpose: core VFIO kernel API for device drivers, migration, logging, irqfd, and iommufd/group integration. Important symbols: `vfio_device`, `vfio_device_ops`, `vfio_migration_ops`, `vfio_log_ops`, registration/open-count/dev-set helpers, feature/ioctl validation helpers, pin/unpin/DMA helpers, virqfd helpers. Dependencies: IOMMU/iommufd, MM, workqueue, poll, cdev, UAPI VFIO, UUIDs. Integration role: main contract between VFIO core and bus-specific backends exposing secure userspace device access. Risks: huge surface with many optional callbacks whose combinations matter; config-dependent members/functions substantially change behavior; migration/logging semantics are strict and stateful. Study notes: `vfio_device` embeds both driver-visible public fields and core-private lifecycle state; inline validators (`vfio_check_feature`, `vfio_check_precopy_ioctl`) encode UAPI rules worth reusing exactly.
