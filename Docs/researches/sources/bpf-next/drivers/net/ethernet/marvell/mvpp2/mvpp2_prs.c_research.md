# Research: sources/bpf-next/drivers/net/ethernet/marvell/mvpp2/mvpp2_prs.c

Source group: `group-002530-c44c38491521`
Grouped report: `Docs/researches/groups/group-002530-c44c38491521_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/mvpp2/mvpp2_prs.c`
- Purpose: programs the PPv2 parser TCAM/SRAM pipeline, builds default parse rules at init, and exposes runtime helpers for MAC/VLAN/flow updates.
- Important symbols: `mvpp2_prs_hw_write/__mvpp2_prs_init_from_hw` are the hardware read/write core; `mvpp2_prs_tcam_*` and `mvpp2_prs_sram_*` are the bitfield encoders; `mvpp2_prs_default_init()` lays out the full lookup chain `MH -> MAC -> DSA/VLAN/VID/L2/PPPoE/IP -> FLOWS`.
- Dependencies/integration: depends on `mvpp2.h` register accessors (`mvpp2_read/write`), `mvpp2_prs.h` constants/layout, Linux net headers for protocol values, and `priv->prs_shadow`/`prs_spinlock` as the software mirror and concurrency guard.
- Risks: parser behavior is encoded by fixed TCAM indices and AI/RI bit conventions, so index collisions or wrong LU shadow metadata can misroute packets silently; visible suspicious cases include `mvpp2_prs_dsa_init()` storing `MVPP2_PE_DSA_DEFAULT` in shadow with `MVPP2_PRS_LU_MAC`, and several IPv6 default entries in `mvpp2_prs_ip6_init()` shadowed as `MVPP2_PRS_LU_IP4`.
- Study notes: free-entry allocation is policy-sensitive (`first_free` scans forward or backward depending on caller); VLAN handling explicitly separates double-VLAN entries from single/triple VLAN entries via reserved AI slots; runtime APIs (`mvpp2_prs_mac_da_accept`, VID filtering, `mvpp2_prs_add_flow`) mutate live parser state under the parser spinlock.
