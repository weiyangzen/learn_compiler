# Research: sources/bpf-next/drivers/infiniband/hw/qedr/qedr_roce_cm.h

Source group: `group-002005-8264556680fa`
Grouped report: `Docs/researches/groups/group-002005-8264556680fa_research.md`

## `sources/bpf-next/drivers/infiniband/hw/qedr/qedr_roce_cm.h`
- **Purpose:** Declaration header for RoCE CM/GSI helpers plus a few small protocol constants.
- **Important symbols/configuration:** GSI limits `QEDR_GSI_MAX_RECV_WR`, `QEDR_GSI_MAX_SEND_WR`, `QEDR_GSI_MAX_RECV_SGE`, `QEDR_ROCE_V2_UDP_SPORT`, inline helper `qedr_get_ipv4_from_gid()`, and the exported GSI QP/CQ functions.
- **Dependencies / integration / risks / study notes:** This header captures the special-case operational envelope for the GSI/LL2 path; the zero UDP source-port constant and raw cast in `qedr_get_ipv4_from_gid()` are small but important assumptions when reading the send-header construction logic.
