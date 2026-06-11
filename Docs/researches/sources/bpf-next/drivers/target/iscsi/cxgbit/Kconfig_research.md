# Research: sources/bpf-next/drivers/target/iscsi/cxgbit/Kconfig

Source group: `group-003352-6cc6240bd3ad`
Grouped report: `Docs/researches/groups/group-003352-6cc6240bd3ad_research.md`

## `sources/bpf-next/drivers/target/iscsi/cxgbit/Kconfig`
- Kconfig switch for Chelsio T4/T5/T6 iSCSI target offload support.
- Important symbols/config: `ISCSI_TARGET_CXGB4` depends on `ISCSI_TARGET`, `CHELSIO_T4`, and `INET`, and selects `CHELSIO_LIB`; built module name is `cxgbit`.
- Dependencies/integration: nests under the iSCSI target Kconfig and gates the cxgbit Makefile/submodule. Study notes: the dependency on Chelsio’s NIC driver stack signals that this code is not standalone fabric logic; it is an offload ULD.
