# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_debugfs.c

Source group: `group-002537-b1880802e9fd`
Grouped report: `Docs/researches/groups/group-002537-b1880802e9fd_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_debugfs.c`

- Purpose: debugfs surface for AF hardware introspection. It creates a large tree of read/write debug nodes for MCS, NPA, NIX, CGX/RPM, NPC, CPT, resource allocation, firmware-shared data, and CN10K/CN20K-specific diagnostics.
- Important symbols/config:
  - Compiled only under `CONFIG_DEBUG_FS`.
  - `RVU_DEBUG_SEQ_FOPS` and `RVU_DEBUG_FOPS` generate most file operations; the file is organized around `*_display()` readers and optional `*_write()` selectors.
  - Top-level init is `rvu_dbg_init()`, which dispatches to subsystem-specific builders: `rvu_dbg_npa_init()`, `rvu_dbg_nix_init()`, `rvu_dbg_cgx_init()`, `rvu_dbg_npc_init()`, `rvu_dbg_cpt_init()`, `rvu_dbg_mcs_init()`.
  - Many write handlers simply store “current LF/context id” in `rvu->rvu_dbg` and later reads dump live hardware/admin-queue state for that selection.
  - The file carries silicon forks throughout: CN20K context printers, CN10K-vs-OTX2 register layouts, RPM-vs-CGX stats naming, optional exact-match/NDC/policer exposure.
- Dependencies:
  - Shared RVU state (`rvu`, `rvu_hwinfo`, `rvu_pfvf`, `rvu_block`) plus subsystem helpers from CGX, MCS, NPC, NPA, NIX, CN20K-specific debug helpers, and AQ mailbox/context read routines.
  - Uses debugfs aux data (`debugfs_create_file_aux_num`, `debugfs_get_aux_num`) to specialize nodes per LMAC or per NIX block.
- Integration role:
  - This is the main operator-facing observability layer for the AF driver.
  - It exposes both static provisioning state and live hardware counters/contexts, including queue contexts, TM topology, MCAM/exact-match tables, CPT engine state, and firmware-shared port data.
- Risks:
  - A lot of output is raw register/context dumping with minimal locking; values are inherently racy and can reflect transient hardware state.
  - `ndc_cache_stats()` computes `lat / req` without guarding `req == 0`, so a zero-request port can trigger a divide-by-zero fault in debugfs.
  - Several paths use fixed-size temporary buffers and manual `copy_to_user` formatting rather than pure seq_file iteration, which is harder to reason about for large systems.
  - Some PCI lookups use hard-coded domain `2` instead of deriving the AF device domain, which can misreport mappings on different PCI topologies.
- Study notes:
  - Treat it as a map of the AF’s observable surface, not as core datapath logic.
  - The useful pattern is “write selector, read dump”: NPA aura/pool, NIX SQ/RQ/CQ/TM, and qsize nodes all follow this.
  - The CPT/NPC/NIX debug sections are especially valuable because they mirror the hardware resources managed in `rvu_cpt.c` and `rvu_devlink.c`.
