## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`

Partial view of a generated AMD GPU GC 9.4.3 register bitfield mask header. It defines C preprocessor constants for register field shifts and masks, with no functions, types, includes, or executable logic visible. The closing `#endif` indicates the real file has an include guard outside this chunk.

**Purpose:** provide symbolic bit positions for MMIO/register programming in the AMD DRM driver. Consumers can compose, extract, and preserve fields using `*_SHIFT` and `*_MASK` macros.

**Important symbols/configuration:**
- `CGTS_CU10_TCPI_CTRL_REG` through `CGTS_CU15_TCPI_CTRL_REG`: per-CU TCPI override/busy/LS/SIMD-busy fields.
- Many `CGTT_*_CLK_CTRL`, `*_CGTT_SCLK_CTRL`, `SQ_*_CLK_CTRL`, `TD_CGTT_CTRL`, `TA_CGTT_CTRL`: clock-gating delay, hysteresis, stall override, soft override, debug, perf, and register/core override fields.
- `SQ_ALU_CLK_CTRL`, `SQ_TEX_CLK_CTRL`, `SQ_LDS_CLK_CTRL`: force-CU-on masks split by shader half, `SH0` low 16 bits and `SH1` high 16 bits.
- `SQ_POWER_THROTTLE`, `SQ_POWER_THROTTLE2`: shader power throttle limits, interval sizing, phase offset, and reference-clock selection.
- `xcd0_gc_hypdec` block: CP/RLC hypervisor and microcode access registers, including PFP/ME/CE/MEC microcode address/data/checksum fields.
- GPU virtualization / SR-IOV fields: `RLC_GPU_IOV_*`, VF enable/mask/doorbell/status/reset/scheduler/int registers, SDMA0-7 preempt/save/restore/busy status.
- `xcd0_gc_utcl2_vmsharedhvdec` block: VF0-15 framebuffer size/offset, IOMMU enable/perf, PCIe ATS enable, MARC base/reloc/len split low/high, XGMI GPUIOV enable bits.
- `xcd0_gc_pspdec` block: PSP-facing debug/security/remap/error registers such as `CPG_PSP_DEBUG`, `CPC_PSP_DEBUG`, `GRBM_SEC_CNTL`, `GRBM_IOV_ERROR_FIFO_DATA`, `RLC_FWL_FIRST_VIOL_ADDR`.
- `sqind` block: shader queue indirect debug/wave state registers, including `SQ_WAVE_MODE`, `SQ_WAVE_STATUS`, `SQ_WAVE_TRAPSTS`, `SQ_WAVE_HW_ID`, GPR/LDS allocation, PC/inst/debug/TTMP/EXEC, and SQ interrupt word layouts.

**Dependencies/integration role:** this header depends only on the C preprocessor. It is likely paired with address/register offset headers; this file supplies field layout only. It is ABI/binary-tooling relevant because these constants encode hardware-visible register layouts used by kernel driver MMIO programming, firmware loading, virtualization control, debugging, and wave-state inspection.

**Risks:** edits are high risk because wrong masks or shifts can write reserved bits, corrupt firmware/microcode loading, break clock-gating behavior, or mis-handle VF/PF isolation. Many fields are repetitive across VF, SDMA, CU, and clock-control instances, so copy/paste drift is a realistic maintenance hazard. Reserved masks should be preserved and not casually written.

**Study notes:** macros use `L`-suffixed hex constants and mostly describe 32-bit register fields. Repeated low/high address patterns, VF0-15 arrays, and SDMA0-7 status blocks are useful landmarks. For register writes, study both the mask and shift together; for full-width `0xFFFFFFFFL` data fields, no packing is needed beyond 32-bit value handling.
