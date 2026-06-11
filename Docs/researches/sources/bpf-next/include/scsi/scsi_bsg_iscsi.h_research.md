# Research: sources/bpf-next/include/scsi/scsi_bsg_iscsi.h

Source group: `group-003845-a192675cbf94`
Grouped report: `Docs/researches/groups/group-003845-a192675cbf94_research.md`

## `sources/bpf-next/include/scsi/scsi_bsg_iscsi.h`
Purpose: iSCSI-specific BSG request/reply ABI for SGIO v4 style passthrough. Important symbols are request class masks, `ISCSI_BSG_HST_VENDOR`, and packed request/reply structs for host-vendor messaging. Dependencies are only generic SCSI definitions plus flexible-array usage. Integration role: shared kernel/userspace ABI for transport vendor extensions over BSG. Risks/study notes: structure layout and packedness are ABI-sensitive; `vendor_id` formatting is delegated to `scsi_netlink.h` requirements noted in comments; only host-vendor messaging is defined here.
