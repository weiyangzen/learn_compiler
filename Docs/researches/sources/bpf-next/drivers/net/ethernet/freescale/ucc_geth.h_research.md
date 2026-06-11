# Research: sources/bpf-next/drivers/net/ethernet/freescale/ucc_geth.h

Source group: `group-002458-f3771e826872`
Grouped report: `Docs/researches/groups/group-002458-f3771e826872_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/ucc_geth.h`
- Purpose: internal hardware ABI/header for the UCC GETH driver; defines register blocks, PRAM layouts, descriptor bits, alignment rules, enums, default constants, and driver-private state.
- Important symbols/config: packed MMIO/PRAM structs (`struct ucc_geth`, `struct ucc_geth_{tx,rx}_global_pram`, `struct ucc_geth_init_pram`), BD/status macros (`T_*`, `R_*`), alignment defaults, statistics mode enums, VLAN/QoS/thread enums, `struct ucc_geth_info`, and `struct ucc_geth_private`.
- Dependencies/integration: imports QE/UCC core headers and kernel phylink/list/net types; `ucc_geth.c` depends on these layouts matching firmware/hardware exactly, and `ucc_geth_ethtool.c` depends on stats/register struct ordering.
- Risks/study notes: this is binary-tooling-sensitive code because almost every packed struct is written directly to hardware-visible memory; some comments admit guessed alignments, so hardware documentation matters; queue/ring macros imply power-of-two math even where validation is weaker.
