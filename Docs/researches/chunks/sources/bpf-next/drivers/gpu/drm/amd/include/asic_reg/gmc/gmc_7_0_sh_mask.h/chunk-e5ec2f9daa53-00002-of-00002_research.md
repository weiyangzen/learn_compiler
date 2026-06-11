## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_7_0_sh_mask.h`

This chunk is a register bitfield definition table for AMD GMC 7.0 hardware. It contains only `#define` macros for bit `MASK` and `SHIFT` values, so its purpose is to let driver code encode/decode MMIO register fields without hardcoding literals.

- Purpose: expose symbolic bit layouts for GMC/VM/memory-controller registers. The chunk covers several domains: `GMCON_*` power/stutter-control registers, `VM_*` L2/context/page-table/fault/invalidate registers, `MC_ARB_*` arbitration tuning, `MC_FUS_*` DRAM topology/aperture/arbitration registers, and `CHUB_ATC_L1_*` ATC/TLB debug/status fields.
- Important symbols/configuration:
  - `GMCON_MISC*`, `GMCON_STCTRL_*`, `GMCON_PERF_MON_*`, `GMCON_PGFSM_*`: low-power state control, register-save windows, perf monitor thresholds/results, and PGFSM read/write command formatting.
  - `VM_L2_CNTL*`, `VM_CONTEXT{0,1}_CNTL*`, `VM_INVALIDATE_{REQUEST,RESPONSE}`, `VM_CONTEXT*_PROTECTION_FAULT_*`: VM cache enablement, invalidate policy, per-context fault behavior, page-table base/start/end, and fault reporting.
  - `VM_PRT_*`, `VM_CONTEXTS_DISABLE`, `VM_FAULT_CLIENT_ID`: partial resident texture handling, VM context gating, and fault client filtering.
  - `MC_ARB_HARSH_*`: memory arbitration priority/bandwidth/stall knobs split across read/write groups.
  - `MC_FUS_DRAM*`, `MC_FUS_ARB_GARLIC*`: DRAM chip-select/base/limit/address-mapping/aperture fields and “garlic” client priority/isoc controls.
  - `CHUB_ATC_L1_DEBUG_TLB`, `CHUB_ATC_L1_STATUS`: translation cache debug/status controls.
- Dependencies: the visible chunk has no includes, types, or functions; it is pure preprocessor data. Its practical dependency is on caller code using the matching register names and applying `MASK`/`SHIFT` consistently when reading or programming hardware registers.
- Integration role: this header is ABI/tooling-relevant because these constants define the software view of hardware register layouts. Any consumer that builds register values, decodes fault/status words, or scripts/register tooling against GMC 7.0 must stay aligned with these macros.
- Risks:
  - Untyped macros provide no validation; mixing a field’s `MASK`/`SHIFT` with the wrong register is easy.
  - Large repeated families (`VM_CONTEXT0/1`, domains `0..15`, arbitration groups `0..7`) are error-prone for manual edits and reviews.
  - Semantics are encoded only in names; no comments explain legal values or cross-field constraints.
  - The first visible line is truncated (`ISC__STCTRL_DISABLE_GMC_OFFLINE__SHIFT 0x1a`), so this chunk should be treated as a partial view, not a standalone compilable header excerpt.
- Study notes:
  - Read this as generated register metadata, not hand-authored logic.
  - The naming convention is consistent: `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`.
  - For reverse engineering driver behavior, start from the subsystem prefixes (`GMCON`, `VM`, `MC_ARB`, `MC_FUS`, `CHUB_ATC`) and map code writes/reads back to these fields.
