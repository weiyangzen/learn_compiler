# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_cn10k.c

Source group: `group-002536-3af5a3582ba9`
Grouped report: `Docs/researches/groups/group-002536-3af5a3582ba9_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_cn10k.c`
- Purpose: CN10K-specific AF support, mainly programmable channel layout and APR/LMTST map-table management.
- Important symbols/configuration: LMT map table constants (`LMT_MAPTBL_ENTRY_SIZE`, `LMT_MAP_ENTRY_ENA`, word1 offset), helpers for SMMU translation (`rvu_get_lmtaddr()`), per-pcifunc table indexing (`rvu_get_lmtst_tbl_index()`), and programmable-channel setup for NIX/LBK/RPM.
- Core behavior: `rvu_mbox_handler_lmtst_tbl_setup()` can translate a caller-provided LMT IOVA to PA, repoint a pcifunc’s LMT base, share another pcifunc’s LMT region, and modify scheduling/prefetch bits in table word1. Original values are cached in `struct rvu_pfvf` and restored by `rvu_reset_lmt_map_tbl()` during FLR. `rvu_set_channels_base()` computes contiguous channel bases for LBK/SDP/CGX/CPT when hardware exposes programmable channels, and `rvu_program_channels()` pushes those bases into NIX, LBK, and RPM hardware.
- Dependencies/integration: wired into generic AF probe/FLR flows through prototypes in `rvu.h`; uses CGX register helpers for RPM programming and RVU MMIO for APR/NIX programming.
- Risks: LMT table ops repeatedly `ioremap_wc()` the full table for each read/write, which is simple but expensive and sensitive to correct size math from APR config. Channel layout assumes CPT channels must live in the 2048-4095 space; failure to fit returns hard error and blocks bring-up. Shared LMT-region setup can create cross-function coupling that must be undone on FLR, hence the saved original values are critical.
- Study notes: the main CN10K deltas visible here are not datapath algorithms but hardware address-space programming. Focus on how this file extends generic RVU lifecycle hooks rather than replacing them.
