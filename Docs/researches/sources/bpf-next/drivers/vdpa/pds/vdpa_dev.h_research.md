# Research: sources/bpf-next/drivers/vdpa/pds/vdpa_dev.h

Source group: `group-003468-79d1d92fb93e`
Grouped report: `Docs/researches/groups/group-003468-79d1d92fb93e_research.md`

## `sources/bpf-next/drivers/vdpa/pds/vdpa_dev.h`
Purpose: shared runtime structures for the Pensando vDPA device.

Important symbols/configuration: `struct pds_vdpa_vq_info` stores queue readiness, guest addresses, queue length, IRQ identity, notify mapping, doorbell/state indexes, callback, and owning device; `struct pds_vdpa_device` embeds `vdpa_device`, fixed-size `vqs[]`, feature state, queue count, MAC, config callback, and notifier block; constants include `PDS_VDPA_MAX_QUEUES`, `PDS_VDPA_MAX_QLEN`, and `PDS_VDPA_PACKED_INVERT_IDX`.

Dependencies/integration: used across adminq, debugfs, and vDPA ops.

Risks/study notes: queue array is statically sized at 65, so management info clamps `max_supported_vqs` to stay within that limit.
