## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`

Partial view of a generated AMDGPU GC 9.0 shader/register mask header. This chunk consists entirely of C preprocessor constants defining bit shifts and masks for GPU register fields. It has no functions, types, includes, or executable logic in the visible range.

Purpose:
- Provides symbolic `__SHIFT` and `__MASK` constants for packing/unpacking fields in AMD GC 9.0 graphics, command processor, shader, cache, GDS, and performance-monitor registers.
- The naming pattern is consistent: `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.

Important register groups visible:
- Command processor / draw state: `CP_DISPATCH_INDR_ADDR_HI`, `CP_INDEX_BASE_ADDR(_HI)`, `CP_INDEX_TYPE`, `CP_SAMPLE_STATUS`, `CP_ME_COHER_*`, `CP_PERFMON_CNTL`, `CP_DRAW_*`.
- Geometry / vertex input: `VGT_*`, `IA_MULTI_VGT_PARAM`, `WD_*`.
- Raster / screen trap state: `PA_SC_*`, `PA_SU_*`.
- Shader/thread tracing: `SQ_THREAD_TRACE_*`, including base, size, masks, mode, status, write pointer, user data.
- Shader/cache controls: `SQC_CACHES`, `SQC_WRITEBACK`.
- GDS atomic/resource/OA controls: `GDS_*`.
- SPI configuration: `SPI_CONFIG_CNTL*`.
- Performance counters:
  - Counter data registers in `gc_perfddec`: `*_PERFCOUNTER*_LO/HI`.
  - Select/config registers in `gc_perfsdec`: `*_PERFCOUNTER*_SELECT`, `*_SELECT1`, `*_FILTER`, `RLC_SPM_*`.
  - UTCL2 / VM L2 counters: `ATC_L2_PERFCOUNTER_*`, `MC_VM_L2_PERFCOUNTER_*`.

Dependencies and integration role:
- Intended to be included by AMDGPU driver code that writes MMIO/register fields or decodes hardware state.
- Complements address/register-name headers: this file provides field layout, not register offsets.
- These constants are ABI-adjacent for kernel-to-hardware interaction: incorrect values would program hardware registers incorrectly.

Risks:
- High risk from manual edits: masks and shifts encode hardware specification details and should stay generated/source-of-truth aligned.
- Some fields use full-width masks such as `0xFFFFFFFFL`; consumers must use suitably sized unsigned arithmetic to avoid sign-extension or truncation surprises.
- Reserved/unused fields are explicitly defined in several registers; writing them accidentally may violate hardware expectations.
- The visible chunk begins and ends mid-file, so include guards, generation metadata, and surrounding register context are not visible here.

Study notes:
- Repeated counter patterns show how each GPU block exposes low/high data registers and separate select registers.
- Many select registers pack multiple event selectors plus counter/SPM/perf modes into one 32-bit register.
- `SQ_THREAD_TRACE_*` is a useful cluster for studying shader trace capture setup: buffer base/size, token masks, shader-stage masks, status, and write pointer are all represented.
