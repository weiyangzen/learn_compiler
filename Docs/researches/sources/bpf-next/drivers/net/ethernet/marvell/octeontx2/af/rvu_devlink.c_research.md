# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_devlink.c

Source group: `group-002537-b1880802e9fd`
Grouped report: `Docs/researches/groups/group-002537-b1880802e9fd_research.md`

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
