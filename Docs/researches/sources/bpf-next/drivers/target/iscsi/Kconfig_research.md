# Research: sources/bpf-next/drivers/target/iscsi/Kconfig

Source group: `group-003352-6cc6240bd3ad`
Grouped report: `Docs/researches/groups/group-003352-6cc6240bd3ad_research.md`

## `sources/bpf-next/drivers/target/iscsi/Kconfig`
- Kconfig entry for the in-kernel iSCSI target fabric.
- Important symbols/config: `ISCSI_TARGET` depends on `INET` and selects `CRC32`, `CRYPTO`, and `CRYPTO_HASH`; it also sources the Chelsio offload sub-Kconfig.
- Dependencies/integration: gates `drivers/target/iscsi/Makefile` and enables the cxgbit offload option underneath. Study notes: the help text describes the iSCSI target as part of the broader SCSI target stack configured through configfs, so this is a fabric module, not the core target layer.
