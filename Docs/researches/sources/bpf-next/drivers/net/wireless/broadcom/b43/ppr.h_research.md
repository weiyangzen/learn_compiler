# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/ppr.h

Source group: `group-002777-719a6b959a3d`
Grouped report: `Docs/researches/groups/group-002777-719a6b959a3d_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/ppr.h`
Purpose: compact type definition for power-per-rate tables and declarations for the helper routines in `ppr.c`.

Important symbols/configuration: rate-group sizes are fixed by `B43_PPR_CCK_RATES_NUM`, `B43_PPR_OFDM_RATES_NUM`, `B43_PPR_MCS_RATES_NUM`, with total flattened size `B43_PPR_RATES_NUM`. `struct b43_ppr_rates` names the supported groups: `cck`, `ofdm`, `ofdm_20_cdd`, `mcs_20`, `mcs_20_cdd`, `mcs_20_stbc`, `mcs_20_sdm`. `struct b43_ppr` overlays those groups with `__all_rates[]` for bulk iteration.

Dependencies: only `linux/types.h` plus forward declarations of `struct b43_wldev` and `enum b43_band`.

Integration role: this header is the stable in-driver representation of board/runtime power limits. Other PHY code can either address semantic subarrays or iterate the flat array.

Risks: the union layout is relied on explicitly by `BUILD_BUG_ON` in `b43_ppr_clear`; adding fields or reordering rate groups would silently break generic walkers unless updated everywhere.

Study notes: this is a data-model header. The most important design choice is the union between structured rate groups and contiguous bytes, enabling both readable indexed access and bulk transforms.
