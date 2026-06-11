# Research: sources/bpf-next/include/scsi/scsi_transport_fc.h

Source group: `group-003845-a192675cbf94`
Grouped report: `Docs/researches/groups/group-003845-a192675cbf94_research.md`

## `sources/bpf-next/include/scsi/scsi_transport_fc.h`
Purpose: Fibre Channel transport class definitions for hosts, rports, vports, FC target attributes, statistics, and driver callback template. Important symbols are FC port/state/type enums, role/speed/class bitmasks, `struct fc_vport`, `fc_rport`, `fc_host_attrs`, `fc_function_template`, and helpers like `fc_remote_port_chkready()` and `fc_vport_set_state()`. Dependencies include bsg, netlink/vendor-event support, host core, and request queues. Integration role: defines the FC transport’s sysfs-visible model and the driver/transport callback contract for discovery, stats, NPIV vports, BSG, dev-loss handling, and host event publication. Risks/study notes: many fields are transport-managed and mirrored into sysfs; readiness logic turns port state/flags into host-byte-style SCSI result codes; comments explicitly distinguish fixed vs dynamic vs private attributes, which is useful when reviewing driver responsibilities.
