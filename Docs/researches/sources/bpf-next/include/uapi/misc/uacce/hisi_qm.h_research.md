# Research: sources/bpf-next/include/uapi/misc/uacce/hisi_qm.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/misc/uacce/hisi_qm.h`
Purpose: Hisilicon queue-manager extension ABI layered on top of UACCE. Important symbols are `struct hisi_qp_ctx`, `struct hisi_qp_info`, API version strings, and ioctls `UACCE_CMD_QM_SET_QP_CTX`/`SET_QP_INFO`. Depends on `linux/types.h`; integration role is accelerator-specific queue provisioning parameters. Risk/study note: version strings indicate evolving user ABI families; queue context/info must match underlying hardware algorithm type.
