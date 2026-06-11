## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_cpt.c`

- Purpose: AF-side control path for the CPT block. It wires CPT interrupts, mailbox handlers, LF allocation/free/reset, inline IPsec enablement, privileged register access, status queries, RXC/context-cache handling, and CPT init-time capability setup.
- Important symbols/config:
  - PCI IDs `PCI_DEVID_OTX2_CPT_PF` / `PCI_DEVID_OTX2_CPT10K_PF` identify the CPT PF during AF probe.
  - `cpt_max_engines_get()`, `cpt_10k_flt_nvecs_get()` size engine fault interrupt handling from `CPT_AF_CONSTANTS1`.
  - Interrupt path is split between OTX2 and newer CN10K-style devices: `cpt_register_interrupts()` / `cpt_10k_register_interrupts()` and matching unregister helpers.
  - Mailbox entry points are the `rvu_mbox_handler_cpt_*` functions; they enforce PF/VF ownership, map per-PF/VF local slots to global CPT LFs, and program `CPT_AF_LFX_*` registers.
  - RXC/context handling is gated by `hw->cap.cpt_rxc`; `rvu_cpt_ctx_flush()` and `cpt_rxc_teardown()` are only relevant on newer silicon paths.
- Dependencies:
  - Heavy reliance on shared RVU infrastructure: `rvu_read64/write64`, `rvu_get_lf`, `rvu_get_blkaddr_from_slot`, PF/VF mapping helpers, BAR2 alias selection, mailbox transport, and NIX/SSO block validation.
  - Cross-block coupling exists for inline IPsec: CPT LF state is validated against NIX and SSO PF_FUNC mappings, and inbound context flush uses a CPT instruction sent via AF->PF mailbox plus NIX CPT credit programming.
- Integration role:
  - This file is the AF authority for CPT hardware ownership and safe exposure to PF/VFs.
  - It is also the bridge between CPT and the rest of the packet pipeline: NIX LF associations, SSO LF associations, inline IPsec direction control, and queue teardown before LF reset/free.
- Risks:
  - `cpt_inline_inb_lf_cmd_send()` records several failures/timeouts in `rc` but always returns `0`; callers can treat failed drain/flush as success.
  - `get_ctx_pc()` appears to populate `ctx_wback_*` and `ctx_psh_*` from the `FFETCH` registers, which looks suspiciously copy-pasted and may report wrong counters.
  - Multiple teardown/poll loops use fixed microsecond-level hard timeouts and only warn on expiry, so AF state can continue after partial hardware quiesce.
  - `validate_and_update_reg_offset()` is the only guard for PF/VF register reads/writes; mistakes there would expose privileged CPT state.
- Study notes:
  - Read this file in three passes: interrupt model, mailbox API surface, then teardown/flush path.
  - Track OTX2 vs non-OTX2 branches carefully; many semantics change only on CN10K-class parts.
  - The LF lifecycle is: allocation/programming -> optional inline IPsec config -> teardown/reset/free, with context flush/RXC drain as special cleanup for inbound paths.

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

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_devlink.c`

- Purpose: devlink integration for the AF driver. It registers health reporters for NPA/NIX AF interrupts, defines runtime devlink params, and exposes eswitch mode control.
- Important symbols/config:
  - `rvu_register_dl()` / `rvu_unregister_dl()` are the lifecycle entry points.
  - Health reporter families exist for NIX and NPA: interrupt handlers capture event registers into `rvu_*_event_ctx`, disable the interrupt source, then queue work that calls `devlink_health_report()`.
  - Reporter dump/recover callbacks are generated via `RVU_REPORTERS(...)` from the header and routed through `rvu_nix_report_show()` / `rvu_npa_report_show()`.
  - Driver params:
    - `dwrr_mtu`
    - `npc_mcam_high_zone_percent`
    - `npc_def_rule_cntr`
    - `nix_maxlf`
    - CN20K-only `npc_defrag`
    - exact-match-capable systems only `npc_exact_feature_disable`
  - `rvu_devlink_ops` adds eswitch mode switching between legacy and switchdev.
- Dependencies:
  - Linux devlink health/param APIs, PCI IRQ vectors, shared RVU interrupt naming/allocation arrays, NIX/NPA register definitions, NPC exact-match/defrag helpers, and switch control helpers.
  - Reporter code assumes AF register read/write helpers and block discovery helpers are reliable during error handling.
- Integration role:
  - This is the AF driver’s administrative control/health surface for user space.
  - It translates raw AF interrupt states into structured devlink health reports and exposes a few high-impact runtime tuning knobs around scheduler MTU, MCAM layout, exact-match, defrag, and NIX LF sizing.
- Risks:
  - `rvu_nix_af_rvu_ras_handler()` reads `NIX_AF_ERR_INT` but reports it as RAS and clears `NIX_AF_RAS`; that looks like a register mismatch.
  - Both `rvu_npa_register_reporters()` and `rvu_nix_register_reporters()` create and store `rvu_dl->devlink_wq`; the second assignment overwrites the first, implying a workqueue leak and muddled ownership.
  - Destruction paths free reporter state but never visibly flush/destroy the workqueue, so queued work can outlive reporter memory.
  - Partial reporter-creation failures have multiple early returns after allocations/reporter creation, with no local unwind; cleanup depends on higher-level destroy logic and is easy to get wrong.
- Study notes:
  - The reporter flow is consistent: IRQ -> snapshot register -> clear/disable source -> queue work -> devlink dump/recover re-enables source.
  - The parameter handlers are a good index of mutable AF policy knobs.
  - `nix_maxlf` is especially invasive because it tears down and rebuilds NPC MCAM resources around NIX LF count changes.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_devlink.h`

- Purpose: private header for the AF devlink layer. It defines reporter-op boilerplate, event-context structs, reporter bundles, and the top-level `rvu_devlink` container.
- Important symbols/config:
  - `RVU_REPORTERS(_name)` macro generates `struct devlink_health_reporter_ops` instances from the naming convention used in `rvu_devlink.c`.
  - `enum npa_af_rvu_health` / `enum nix_af_rvu_health` define reporter categories.
  - `struct rvu_npa_event_ctx` and `struct rvu_nix_event_ctx` store the last captured AF interrupt register values.
  - `struct rvu_npa_health_reporters` / `struct rvu_nix_health_reporters` bundle the reporter handles and deferred work items.
  - `struct rvu_devlink` ties together the devlink instance, owning `rvu`, shared workqueue pointer, and both reporter families.
- Dependencies:
  - Requires devlink types, workqueue types, and the core `struct rvu` declaration from the wider AF driver.
  - The macro depends on exact function names existing in `rvu_devlink.c`.
- Integration role:
  - This header is the glue contract between AF core code and the devlink implementation.
  - It also codifies the split between NPA and NIX health state while keeping a single `rvu_devlink` object attached to `struct rvu`.
- Risks:
  - The single `devlink_wq` in `struct rvu_devlink` is shared by both NPA and NIX reporter code; the C file currently treats it as separately owned.
  - `RVU_REPORTERS` is terse but brittle: a naming mismatch silently becomes a build break.
- Study notes:
  - Read this header first when tracing devlink reporter ownership; it shows the object graph clearly.
  - The header is intentionally small: almost all behavior lives in `rvu_devlink.c`, but the struct layout explains why that file’s lifetime/cleanup mistakes matter.
