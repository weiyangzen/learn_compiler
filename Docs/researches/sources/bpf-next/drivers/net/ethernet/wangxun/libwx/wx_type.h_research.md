# Research: sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_type.h

Source group: `group-002674-12617b4e11ea`
Grouped report: `Docs/researches/groups/group-002674-12617b4e11ea_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_type.h`
- Core shared hardware/driver type and register-definition header for PF and VF drivers. It defines register addresses, bitfields, descriptor layouts, ring/vector structures, VF state, adapter state, and inline MMIO helpers.
- Important symbols for this subset: `struct wx`, `struct vf_data_storage`, `struct vf_macvlans`, PF flag enums, `VMDQ_P`, `WX_VF_REG_OFFSET`, `WX_VF_IND_SHIFT`, VM/VLAN/mailbox-related register macros, and `wr32/rd32/wr32m`.
- Integration role: every visible source file depends on this header for ABI-like struct layout and hardware register encoding; it is effectively the shared contract between common lib code and chip-family drivers.
- Risks/study notes: `struct wx` is very broad and couples PF, VF, PTP, mailbox, rings, and interrupt state; changes here are high-impact. `VMDQ_P(p)` captures `wx` implicitly, so it only works in scopes with a `wx` variable. Register macros encode silicon-specific behavior that higher layers assume is stable.
