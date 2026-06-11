## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`

This chunk is a generated AMD GC 9.0 register field mask/shift header. It provides C preprocessor constants for bitfield extraction and construction, mostly in the `REG__FIELD__SHIFT` and `REG__FIELD_MASK` naming pattern. The visible portion is data-only: no functions, types, includes, or executable logic.

Important symbol groups visible here:

- Command processor and RLC microcode access: `CP_CE_UCODE_*`, `CP_MEC_ME*_UCODE_*`, `RLC_GPM_UCODE_*`, `RLC_GPU_IOV_UCODE_*`.
- GRBM indexing/control: `GRBM_GFX_INDEX_SR_*`, `GRBM_GFX_CNTL_SR_*`, `GRBM_CAM_*`, including broadcast and per-SE/SH/instance selectors.
- GPU IOV / virtualization controls: `RLC_GPU_IOV_*` fields for VF enablement, scheduler registers, active function IDs, doorbell status/set/clear, VM/SDMA busy status, virtual reset request, SMU/RLC responses, interrupts, scratch registers, and SDMA preempt/save/restore status.
- CAC indirect blocks: `GC_CAC_*` and `SE_CAC_*` define clock/activity counter control, override select/value, weight registers, and accumulator fields across many graphics blocks such as `SQ`, `SPI`, `TCC`, `TCP`, `TD`, `CU`, `UTCL2_*`, `EA`, `RMI`.
- SQ debug and wave state: `SQ_DEBUG_STS_*`, `SQ_WAVE_MODE`, `SQ_WAVE_STATUS`, `SQ_WAVE_TRAPSTS`, `SQ_WAVE_HW_ID`, `SQ_WAVE_GPR_ALLOC`, `SQ_WAVE_LDS_ALLOC`, `SQ_WAVE_IB_*`, `SQ_WAVE_PC_*`, `SQ_WAVE_INST_*`, `SQ_WAVE_TTMP*`, `SQ_WAVE_EXEC_*`, and SQ interrupt word layouts.
- DIDT/EDC power-throttling controls: repeated `DIDT_SQ_*`, `DIDT_DB_*`, `DIDT_TD_*`, and partial `DIDT_TCP_*` definitions for control, min/max power, stall patterns, weights, EDC thresholds/status/delay/overflow, and rolling power delta.

Dependencies are implicit: this header is meant to be consumed by AMDGPU driver code that already knows the corresponding register addresses, likely from companion `*_offset.h` files. These macros are ABI/binary-tooling-relevant because they encode hardware-visible bit layouts; callers combine masks and shifts with MMIO register reads/writes.

Integration role: it acts as the field-layout companion for GC 9.0 ASIC register programming. Driver code can use these constants to set individual hardware fields without hardcoding bit positions. The `addressBlock` comments (`gccacind`, `secacind`, `sqind`, `didtind`) segment the register namespace by indirect hardware block.

Risks and gotchas:

- This chunk starts mid-definition (`UCODE_ADDR__SHIFT 0x0`) and ends mid-line, so file-level guards, includes, preceding register groups, and later `DIDT_TCP_*` definitions are not visible.
- Many registers reserve or mark unused bit ranges. Writers must preserve or correctly program these fields according to hardware rules; masks alone do not specify safe values.
- Several patterns repeat across hardware blocks with subtle width differences, e.g. DB EDC stall delays use 6-bit fields while SQ/TD/TCP versions shown use 8-bit fields.
- Mask constants use `L` suffixes and are intended for 32-bit register fields; careless signed arithmetic or missing casts in consumers can cause issues around high-bit masks like `0x80000000L`.
- Names like `OVRRD_*` appear as generated spellings and should not be “fixed” locally unless the whole generated header pipeline changes.

Study notes: treat this as generated hardware specification data, not hand-written logic. When reading users of this file, pair each mask with its shift and the matching register address macro. For debugging GPU hangs or power/throttling behavior, the most relevant visible sections are `SQ_WAVE_*`, `SQ_DEBUG_STS_*`, `RLC_GPU_IOV_*`, and `DIDT_*`.
