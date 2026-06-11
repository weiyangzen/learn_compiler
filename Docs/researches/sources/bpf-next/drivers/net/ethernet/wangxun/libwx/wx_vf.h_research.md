# Research: sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_vf.h

Source group: `group-002674-12617b4e11ea`
Grouped report: `Docs/researches/groups/group-002674-12617b4e11ea_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_vf.h`
- VF public register/API header for the shared VF support code.
- Important content: VF BAR register offsets (`WX_VX*`), queue/interrupt limits, helper macros for RX/TX descriptor control encoding, PF link message decoding (`WX_PFLINK_STATUS`, `WX_PFLINK_SPEED`), and exported VF helper prototypes.
- Integration role: consumed by `wx_vf.c`, `wx_vf_common.c`, `wx_vf_lib.c`, and chip-specific VF drivers such as `ngbevf_main.c`.
- Study note: the header is the VF-side hardware ABI; queue counts are capped here (`WX_VF_MAX_TX_QUEUES`, `WX_VF_MAX_RX_QUEUES`) and later validated in mailbox responses.
