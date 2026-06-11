# Research: sources/bpf-next/drivers/scsi/cxgbi/cxgb3i/Kconfig

Source group: `group-003193-8694dd31f1d4`
Grouped report: `Docs/researches/groups/group-003193-8694dd31f1d4_research.md`

## `sources/bpf-next/drivers/scsi/cxgbi/cxgb3i/Kconfig`
Purpose: configuration entry for Chelsio T3 iSCSI offload support.

Important symbols/configuration:
- `config SCSI_CXGB3_ISCSI`
- Depends on `PCI && INET`
- Selects `NETDEVICES`, `ETHERNET`, `NET_VENDOR_CHELSIO`, `CHELSIO_T3`, `CHELSIO_LIB`, `SCSI_ISCSI_ATTRS`

Dependencies:
- T3 Ethernet/offload stack and SCSI iSCSI attribute support.

Integration role:
- Exposes the T3 iSCSI offload driver to kernel configuration and pulls in the required Chelsio network stack pieces.

Risks:
- Uses `select`, so enabling it can force substantial networking dependencies.

Study notes:
- This is a pure enablement file; transport behavior is all in `cxgb3i.c` plus shared code.
