## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`

Partial AMDGPU GC 9.0 register bitfield header. The visible chunk is entirely preprocessor definitions: for each GPU register field it provides a `__SHIFT` bit offset and a matching `__MASK` constant, used by driver code to compose, extract, and test 32-bit MMIO register values.

Purpose: expose GC 9.0 shader/graphics core register layout for low-level AMD DRM driver code. It does not implement behavior; it is ABI-adjacent hardware description data encoded as C macros.

Important symbol groups visible:
- `GCEA_EDC_CNT*`, `CPF_EDC_*`, `CPG_EDC_*`, `CPC_EDC_*`: EDC/ECC-style SEC/DED/SED count fields for command/data/tag/page memories.
- `GRBM_*`: graphics register bus manager status, power, reset, read/write/IOV error, trap, scratch, and gfx routing fields. Notable masks include `GRBM_STATUS__GUI_ACTIVE_MASK`, `GRBM_SOFT_RESET__SOFT_RESET_*`, and per-SE busy/clean status masks.
- `CP_*`: command processor status, busy, stalled, queue, ring-buffer, micro-engine control, instruction pointer, interrupt-debug, and PRT LOD stats fields. Includes `CP_ME_CNTL`, `CP_MEC_CNTL`, `CP_BUSY_STAT`, `CP_STAT`, `CP_RB*_RPTR`, ROQ/STQ/MEQ availability/stat registers.
- `VGT_*`, `IA_*`, `WD_*`, `PA_*`: primitive assembly / vertex geometry / work distributor / scan converter controls, status, FIFO sizing, cache invalidation, binning events, UTCL1 controls, and pipeline enhancement knobs.
- `SQ_*`, `SQC_*`, `LDS_*`, `SH_MEM_*`: shader queue/cache/LDS/runtime/memory configuration, UTCL1 control/status, shader trap memory base/address fields, DSM/error-injection-related fields. The chunk ends mid-definition in `SQC_DSM_CNTLB`.

Dependencies are minimal and implicit: this header only needs the C preprocessor and a consumer that knows the corresponding register addresses, likely from paired `*_d.h`/offset headers. It defines include guards but no types, functions, structs, or includes.

Integration role: driver code can use these macros with register read/write helpers to isolate fields, for example `(value & GRBM_STATUS__CP_BUSY_MASK)` or `(field << CP_ME_CNTL__ME_HALT__SHIFT) & CP_ME_CNTL__ME_HALT_MASK`. Because names encode register and field, this header is likely generated from AMD register databases and shared across many GC 9.0 ASIC paths.

Risks:
- Constants are hardware-contract values; a wrong mask or shift can cause bad MMIO writes, hangs, incorrect reset behavior, or misleading diagnostics.
- Many fields are control/debug/reset/error-injection related, so accidental use outside the intended sequence is high impact.
- Several masks cover reserved/spare fields; driver code should avoid writing arbitrary values into them unless required by documented workarounds.
- The file is partial here, ending inside `SQC_DSM_CNTLB`, so no conclusion can be drawn about the complete header closure or later register groups.

Study notes:
- Treat suffixes consistently: `__SHIFT` gives the low bit, `__MASK` gives the already-positioned mask.
- Status registers are mostly read/test; control registers such as `GRBM_SOFT_RESET`, `CP_ME_CNTL`, `CP_MEC_CNTL`, `*_UTCL1_CNTL*`, and `PA_SC_ENHANCE*` are write-sensitive.
- Repeated patterns across engines are useful: `*_BUSY`, `*_STALL*`, `*_RPTR/WPTR`, `*_AVAIL`, and `*_CNTL` names indicate diagnostic versus configuration usage.
- Pair this file with the corresponding register-offset header before studying call sites; masks alone do not identify MMIO addresses.
