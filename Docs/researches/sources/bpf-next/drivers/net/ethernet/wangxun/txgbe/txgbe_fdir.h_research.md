# Research: sources/bpf-next/drivers/net/ethernet/wangxun/txgbe/txgbe_fdir.h

Source group: `group-002674-12617b4e11ea`
Grouped report: `Docs/researches/groups/group-002674-12617b4e11ea_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/txgbe/txgbe_fdir.h`
- Public header for Flow Director/ATR entry points.
- Exposes perfect-hash generation, ATR sample hook, mask/filter programming, top-level FDIR configure, and cleanup.
- Integration role: wired into `struct wx` callbacks in `txgbe_sw_init` and used by ethtool rule management.
- Study note: this header is small because the real state lives in `struct txgbe` and `struct wx`.
