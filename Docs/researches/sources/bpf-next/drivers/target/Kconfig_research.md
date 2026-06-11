# Research: sources/bpf-next/drivers/target/Kconfig

Source group: `group-003352-6cc6240bd3ad`
Grouped report: `Docs/researches/groups/group-003352-6cc6240bd3ad_research.md`

## `sources/bpf-next/drivers/target/Kconfig`
- Top-level Kconfig entry for the target-core subsystem: enables `TARGET_CORE` and the major backend plugins (`IBLOCK`, `FILEIO`, `PSCSI`, `USER2`), then includes fabric-specific submenus.
- Important symbols/config: `TARGET_CORE` depends on `BLOCK` and selects `CONFIGFS_FS`, `CRC_T10DIF`, `SCSI_COMMON`, `SGL_ALLOC`; backend symbols gate block, file, SCSI passthrough, and userspace target implementations. `TCM_USER2` is explicitly the supported userspace ABI version.
- Dependencies/integration: feeds the `drivers/target/Makefile` object selection and sources deeper Kconfig trees for loopback, FC, iSCSI, SBP, and remote target support. Study notes: this file is the configuration root for the whole target stack, so symbol dependencies here explain why later Makefiles compile or skip modules.
