# Research: sources/bpf-next/drivers/net/ethernet/sunplus/spl2sw_int.c

Source group: `group-002663-b67ef3af96f5`
Grouped report: `Docs/researches/groups/group-002663-b67ef3af96f5_research.md`

## `sources/bpf-next/drivers/net/ethernet/sunplus/spl2sw_int.c`
Handles Sunplus RX/TX completion via NAPI and the shared interrupt handler, with descriptor consumption, skb replacement, stats updates, and interrupt mask toggling around polling. It depends on `spl2sw_common` rings/registers and Linux NAPI/DMA helpers; the main visible correctness risk is unconditional `napi_complete()` in both poll functions even when `budget` may be exhausted, plus fragile TX stats attribution via `ffs(FIELD_GET(TXD_VLAN, cmd))`.
