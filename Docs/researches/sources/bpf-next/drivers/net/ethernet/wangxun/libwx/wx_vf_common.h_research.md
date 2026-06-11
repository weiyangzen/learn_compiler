# Research: sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_vf_common.h

Source group: `group-002674-12617b4e11ea`
Grouped report: `Docs/researches/groups/group-002674-12617b4e11ea_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_vf_common.h`
- Public header for shared VF lifecycle operations.
- Exposes VF PM hooks, IRQ request, reset, Rx-mode/configure helpers, and netdev open/close entry points used by chip-specific VF drivers.
- Integration role: `ngbevf_main.c` binds directly to these helpers rather than reimplementing VF lifecycle code.
- Study note: this header intentionally keeps chip-specific variation small; most VF behavior is centralized in libwx.
