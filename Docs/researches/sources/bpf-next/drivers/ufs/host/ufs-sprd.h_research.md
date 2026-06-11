# Research: sources/bpf-next/drivers/ufs/host/ufs-sprd.h

Source group: `group-003396-2dd4c98e5936`
Grouped report: `Docs/researches/groups/group-003396-2dd4c98e5936_research.md`

## `sources/bpf-next/drivers/ufs/host/ufs-sprd.h`
- Purpose: Unisoc private definitions for vendor MIBs, syscon bits, reset/syscon/vreg indexes, and host/private data structures.
- Important symbols/config: vendor attribute IDs like `RXSQCONTROL`, `CBRATESEL`, `VS_MPHYDISABLE`; secure call ID `SPRD_SIP_SVC_STORAGE_UFS_CRYPTO_ENABLE`; `struct ufs_sprd_priv` embeds reset/syscon/vreg inventories plus a `ufs_hba_variant_ops`.
- Dependencies: coupled to `ufs-sprd.c` and core UFS types.
- Integration role: provides the data-model used to describe per-SoC wiring and resource names, letting `ufs_sprd_common_init()` remain table-driven.
- Risks: the private struct embeds variant ops by value, so match data points into static storage; changes must preserve object lifetime and layout assumptions.
- Study notes: map enum indexes to how `n6_ufs` fills `rci[]`, `sysci[]`, and `vregi[]`.
