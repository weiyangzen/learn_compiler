## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`

**Purpose:** Partial generated-style AMD GPU register bitfield header for GC 11.0.3. This chunk defines `#define` constants for register field shifts and masks, mostly RLC/RLCS/GPM/SPM/SMU/IMU/doorbell/power-management/status blocks. It is not executable logic; it is ABI-like hardware interface data used by driver code to compose, mask, decode, and poll MMIO register values.

**Important symbols/configuration:**  
Defines `__SHIFT` and `_MASK` pairs for many RLC registers, including clock counters (`RLC_CLK_COUNT_STAT`, `RLC_GPU_CLOCK_*`, capture/count LSB/MSB), RLCG/RLCV/RLCP/XT doorbell ranges/control/status/data registers, power gating and residency counters (`RLC_PG_CNTL`, `RLC_AUTO_PG_CTRL`, `RLC_*_RESIDENCY_*`), CGCG/CGLS controls, WGP power status/request masks, SERDES controls/busy/status, SRM command/index/data registers, UTCL1 controls/errors/status, shader profiling (`RLC_SPP_*`), interrupt/vector controls (`RLC_GFX_IH_*`, `RLC_XT_INT_VEC_*`, `RLC_RLCS_*_INT_*`), SMU command/message/argument/safe-mode registers, IMU bootload/reset/vector fields, and RLCS decoder/status/power-brake/deep-sleep controls.

**Dependencies:**  
This chunk has no includes, functions, types, or compile-time conditionals visible. It depends only on the C preprocessor and consumers using matching register address definitions elsewhere. Naming implies paired use with generated ASIC register address headers and AMD DRM helpers that shift/mask fields before MMIO access.

**Integration role:**  
Driver code can use these constants to safely set or test individual hardware bits without hard-coding numeric positions. The file is especially relevant to low-level GPU bring-up, power management, firmware/IMU bootload sequencing, interrupt routing/clearing, doorbell programming, diagnostic status dumps, and error handling for RLC/RLCS blocks.

**Risks:**  
The chunk starts and ends mid-file; the first visible `MASK 0x00000001L` and final `RLC_RLCS_GCR_DATA_0__PHASE_1_MASK` line are incomplete, so this view alone is not independently compilable. Because these constants encode hardware ABI, incorrect masks/shifts can cause register corruption, missed interrupts, broken power-state transitions, or failed firmware boot. Many registers include reserved masks; consumers must avoid writing reserved bits unless documented by hardware programming sequences. Repeated register families have near-identical layouts, which increases copy/paste or wrong-register-use risk.

**Study notes:**  
Read this file as a register field map: each `//REGISTER` comment is followed by field shifts and masks. Full-width data registers commonly use `0xFFFFFFFFL`; narrow fields use packed bit masks. Doorbell groups repeat the same pattern for RLCG, RLCV, RLCP, and XT. Power/clock management fields are concentrated around `RLC_PG_*`, `RLC_CGCG_*`, `RLC_RLCS_*_DS_*`, and residency counter controls. Debug/status paths include `RLC_GPM_STAT`, `RLC_RLCS_GPM_STAT`, IH client status registers, UTCL1 error registers, and bootload status IDs.
