# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_util.c

Source group: `group-001715-2d717f0e4e8d`
Grouped report: `Docs/researches/groups/group-001715-2d717f0e4e8d_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_util.c`
- Purpose: shared low-level helpers for register IO/logging, scaler programming, CSC setup, QoS LUT writes, MISR control, CDP setup, and clock-force toggling, plus static CSC presets.
- Important symbols: `dpu_reg_write()/dpu_reg_read()` wrap relaxed MMIO and conditional debug logging; `dpu_hw_setup_scaler3()` programs QSEED3/QSEED3Lite state including phase, preload, optional detail enhancer, and LUT uploads; `dpu_hw_csc_setup()` converts S15.16 matrix coefficients to packed hardware format; `dpu_hw_collect_misr()` validates enable/status bits before reading signature.
- Dependencies: consumed broadly by LM, SSPP, WB, and top-level blocks; uses `msm_format` feature predicates and catalog-derived clock-control definitions.
- Integration role: foundational utility layer for register packing logic that would otherwise be duplicated per block.
- Risks/study notes: LUT upload paths assume caller-provided lengths exactly match hardware expectations; scaler op-mode assembly changes with scaler version (`0x1002` vs later); `dpu_hw_clk_force_ctrl()` returns whether the clock was previously not forced, which callers use to decide if they should undo the force-on.
