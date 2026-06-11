## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`

**Purpose:** Partial view of an AMD GPU register bitfield mask/shift header for GC 9.4.3. It contains C preprocessor definitions only: each hardware register field is represented as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The visible chunk starts with an MIT-style AMD copyright/license block and an include guard `_gc_9_4_3_SH_MASK_HEADER`.

**Important symbols/configuration:** The visible address blocks are `xcd0_gc_grbmdec`, `xcd0_gc_cpdec`, `xcd0_gc_padec`, and the start of `xcd0_gc_sqdec`. Major register groups include:
- `GRBM_*`: graphics register bus manager status, read/write/IOV error reporting, soft reset bits, trap/scratch registers, power control, fence ranges.
- `CP_*`: command processor debug/status/busy/stall registers, MEC/ME controls, ring buffer pointers, ROQ/STQ/MEQ/CEQ queue state, interrupt debug flags.
- `VGT_*`, `IA_*`, `WD_*`, `PA_*`: geometry/input assembly/work distributor/primitive assembly/scanner controls, cache invalidation, FIFO sizes, binning event controls, UTCL1 GPUVM controls.
- `SQ_*`, `SQC_*`, `LDS_*`, `SH_*`: shader queue/config/cache/LDS/runtime/debug/UTCL1 controls and status fields.

**Dependencies:** This header has no includes and defines no functions or types. It depends on consumers knowing the corresponding register addresses from companion ASIC register headers. The macro naming convention is designed for driver helpers that compose/extract bitfields from MMIO register values.

**Integration role:** This is hardware-description source used by AMDGPU/DRM code to read, write, mask, and decode GC 9.4.3 registers. It is effectively part of the driver’s hardware ABI layer: the C driver logic can remain symbolic while register layouts stay centralized in generated headers.

**Risks:** Incorrect masks/shifts can cause silent hardware misprogramming, especially around reset/halt fields such as `GRBM_SOFT_RESET`, `CP_ME_CNTL`, and `CP_MEC_CNTL`, or VM/cache invalidation fields like `SQ_UTCL1_CNTL1` and `PA_UTCL1_CNTL1`. Some fields are marked reserved/spare/obsolete; writing them without hardware guidance may be unsafe. This chunk ends mid-definition at `SQ_UTCL1_CNTL2__FORCE_SNOOP_MASK`, so the file is incomplete here and later fields cannot be assessed.

**Study notes:** Treat each register block as a bitfield map, not behavior implementation. Pair every `*_SHIFT` with its matching `*_MASK`; multi-bit masks show field width and placement. The address block comments group related hardware units but do not provide addresses. For practical use, study this alongside the matching register-offset header and the driver code that calls register field helpers.
