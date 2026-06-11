# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_npa.c

Source group: `group-002538-125acbe8372a`
Grouped report: `Docs/researches/groups/group-002538-125acbe8372a_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_npa.c`

- Purpose: AF-side management for NPA block admin queue and NPALF contexts. It allocates/frees aura/pool/QINT context memory, services AQ mailbox requests, disables contexts during teardown, and includes an NDC cacheline-unlock workaround.
- Important symbols/configuration:
  - AQ execution: `npa_aq_enqueue_wait`, `rvu_npa_aq_enq_inst`; mirrors NIX AQ design with result/context/mask staging in AQ result memory.
  - Context tracking: `pfvf->aura_ctx`, `pool_ctx`, `npa_qints_ctx`, plus `aura_bmap`/`pool_bmap` to remember enabled objects.
  - LF lifecycle: `rvu_mbox_handler_npa_lf_alloc`, `rvu_mbox_handler_npa_lf_free`, `rvu_npa_lf_teardown`, `npa_ctx_free`.
  - AQ lockdown under `CONFIG_NDC_DIS_DYNAMIC_CACHING`: `npa_lf_hwctx_lockdown` issues `LOCK` after `INIT`.
  - Init path: `npa_aq_init`, `npa_aq_ndc_config`, `rvu_npa_init`; configures endianness, NDC behavior, CN10K batch DMA cache lines, and AQ backing memory.
  - Errata recovery: `rvu_ndc_fix_locked_cacheline` scans NDC banks/lines and clears illegal locked-invalid metadata states.
- Dependencies/integration:
  - Depends on the RVU framework for LF lookup/reset, AQ allocation, register access, and PF/VF state storage.
  - NPA AQ writes aura `pool_addr` as a translated IOVA into the pool context array; NPA and NIX are therefore coupled through shared qmem/resource conventions, but this file does not reach into NIX policy.
  - Mailbox handlers here are the AF interface used by PF/VF drivers to manage aura/pool hardware contexts.
- Risks / sharp edges:
  - `rvu_npa_aq_enq_inst` assumes `pfvf->aura_ctx` exists even for some pool operations; that coupling is intentional in this code path but worth verifying when changing allocation rules.
  - Bitmaps are the only software record of enable state; AQ failures after partial programming can desynchronize software/hardware.
  - The NDC workaround is hardware-specific and writes metadata directly across all banks/lines; mistakes here would be severe.
  - Context sizes/counts are derived from hardware constants, so ABI/register changes would ripple immediately into memory layout assumptions.
- Study notes:
  - This file is much narrower than `rvu_nix.c`: focus on AQ mechanics, LF memory layout, and teardown.
  - Compare AQ handling with NIX’s implementation; the control flow is intentionally parallel and likely maintained together.
  - The most important non-obvious behavior is aura `INIT` rewriting `pool_addr` from an index to a pool-context IOVA.
