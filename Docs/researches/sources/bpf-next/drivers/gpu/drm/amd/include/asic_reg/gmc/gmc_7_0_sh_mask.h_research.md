# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_7_0_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_7_0_sh_mask.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_7_0_sh_mask.h/chunk-e5ec2f9daa53-00001-of-00002_research.md` |
| 2 | 262144-321295 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_7_0_sh_mask.h/chunk-e5ec2f9daa53-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-e5ec2f9daa53-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_7_0_sh_mask.h`

**Purpose:** This is an AMD GPU GMC 7.0 register field mask/shift header. The visible chunk defines C preprocessor constants for bit masks and bit positions used to encode/decode hardware register fields. It contains no functions, structs, or runtime logic.

**Important symbols/configuration:** The file is guarded by `GMC_7_0_SH_MASK_H`. Macros follow the pattern `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`, typically representing 32-bit register fields. Visible register groups cover memory controller configuration and arbitration (`MC_CONFIG`, `MC_ARB_*`), CITF/hub/RPB/XPB/XBAR paths (`MC_CITF_*`, `MC_HUB_*`, `MC_RPB_*`, `MC_XPB_*`, `MC_XBAR_*`), VM/TLB/aperture controls (`MC_VM_*`, `ATC_*`), performance counters, ECC/GECC status and debug fields, clock/power gating fields, and PASID/VMID mapping registers.

**Dependencies:** The chunk has no `#include`s and depends only on the C preprocessor. Its consumers are expected to combine these constants with register addresses from companion ASIC register headers and with driver read/modify/write helpers elsewhere.

**Integration role:** This header is ABI/binary-tooling-relevant because the numeric masks and shifts encode the hardware programming interface for GMC 7.0. Driver code can use these constants to preserve unrelated register bits, set feature flags, poll status bits, configure VM apertures/TLBs, program memory-controller arbitration, and collect hardware performance counters.

**Risks:** Incorrect values here would silently misprogram hardware registers. Full-width masks such as `0xffffffff`, high-bit fields such as `0x80000000`, repeated per-instance blocks, and many near-identical client throttle/credit definitions make copy/paste errors hard to spot. Some fields are named reserved/debug/TBD, so consumers should avoid treating them as stable behavior without hardware documentation. The provided chunk is truncated at `#define GMCON_M`, so the file’s ending and final guard closure are not visible here.

**Study notes:** Read macro pairs together: mask identifies occupied bits, shift gives the LSB position for extracting or composing values. Repeated register families reveal hardware symmetry, e.g. read/write variants, MCDW/MCDX/MCDY/MCDZ channels, VMID0-15 PASID mappings, and performance counter slots 0-3. This file is best studied alongside code that uses these symbols, since the header itself documents layout but not legal values or sequencing requirements.

### Chunk 2: `chunk-e5ec2f9daa53-00002-of-00002`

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
