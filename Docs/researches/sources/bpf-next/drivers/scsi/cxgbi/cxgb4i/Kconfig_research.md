# Research: sources/bpf-next/drivers/scsi/cxgbi/cxgb4i/Kconfig

Source group: `group-003193-8694dd31f1d4`
Grouped report: `Docs/researches/groups/group-003193-8694dd31f1d4_research.md`

## `sources/bpf-next/drivers/scsi/cxgbi/cxgb4i/Kconfig`
Purpose: configuration entry for Chelsio T4 iSCSI offload support.

Important symbols/configuration:
- `config SCSI_CXGB4_ISCSI`
- Depends on `PCI && INET`, `PTP_1588_CLOCK_OPTIONAL`, `THERMAL || !THERMAL`, `ETHERNET`, `TLS || TLS=n`
- Selects `NET_VENDOR_CHELSIO`, `CHELSIO_T4`, `CHELSIO_LIB`, `SCSI_ISCSI_ATTRS`

Dependencies:
- T4 Ethernet stack and several subsystem availability constraints.

Integration role:
- Exposes the T4 driver and ensures supporting Chelsio/network pieces are present.

Risks:
- Dependency surface is broader than T3, especially the optional subsystem gating.

Study notes:
- The `THERMAL || !THERMAL` and `TLS || TLS=n` patterns are build-compatibility guards rather than functional logic.
