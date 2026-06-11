# Research: sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_sriov.h

Source group: `group-002674-12617b4e11ea`
Grouped report: `Docs/researches/groups/group-002674-12617b4e11ea_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_sriov.h`
- Small PF SR-IOV public header exposing VF-enable bit packing and exported PF-side control entry points.
- Important macros: `WX_VF_ENABLE_CHECK`, `WX_VF_NUM_GET`, `WX_VF_ENABLE` encode VF index plus enable flag in one integer.
- Integration role: included by PF drivers such as `ngbe_main.c`, `txgbe_main.c`, and link/PHY code that needs to notify VFs of link state.
- Study note: this header is interface-only; actual mailbox protocol details live elsewhere (`wx_mbx.h`, `wx_sriov.c`).
