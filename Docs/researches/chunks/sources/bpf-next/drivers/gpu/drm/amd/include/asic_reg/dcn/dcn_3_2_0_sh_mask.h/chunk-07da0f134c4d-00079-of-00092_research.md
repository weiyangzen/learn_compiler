## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

Partial view of a generated-style AMDGPU DCN 3.2 register bitfield header. This chunk contains only preprocessor constants, mostly `#define` pairs for register field shifts and masks. The naming pattern is:

`<register>__<field>__SHIFT` and `<register>__<field>_MASK`

These are used by low-level display/PHY code to pack, unpack, and update hardware register fields without hard-coded bit arithmetic at call sites.

Important symbol families visible:

- `C20_PHY_CR4_SUP_DIG_MPLLA_*` and `MPLLB_*`: MPLL A/B power, calibration, spread-spectrum clocking, fractional config, tuning, and status fields.
- `C20_PHY_CR4_SUP_DIG_ANA_XF_*`: analog interface status/override fields for bandgap, reference clocking, RTUNE, MPLLA/MPLLB analog controls, PMIX, and CREG analog configuration.
- `C20_PHY_CR4_RAWCMN_DIG_*`: common digital control/status, firmware/config completion, APB/ATE ALU, context selection, SRAM boot/load metadata, power-gating, recalibration, and AON control/status fields.
- `C20_PHY_CR4_LANE0_DIG_*`: lane 0 ASIC/TX override, TX p-state, TX power timing, DCC, statistics, clock alignment, LBERT pattern generation, FIFO, and analog TX override fields.

Dependencies are implicit C preprocessor use only. The constants depend on consumers knowing the matching register addresses elsewhere, likely in adjacent ASIC register offset headers. The masks use `L` suffix integer literals and are largely 16-bit fields, so consumers should combine them with register read/write helpers that preserve unrelated bits.

Integration role: this file is ABI/hardware-interface source for AMD display driver code. It defines the bit layout contract between driver logic and DCN 3.2 PHY/common/lane registers. Higher-level code can use these masks and shifts for safe read-modify-write operations, status polling, power sequencing, calibration control, and debug/override paths.

Risks:

- This chunk starts mid-definition (`TIME_2__PCLK_DIS_TIME__SHIFT` appears without its leading `#define` context), so the visible slice is not independently compilable.
- Any incorrect mask/shift value can silently misprogram hardware clocks, PLLs, lane power state, calibration, or PHY reset behavior.
- Many fields are override enables paired with override values; setting only one side can leave hardware in an unintended forced state.
- Reserved masks are present. Driver code should avoid writing reserved bits unless explicitly required by hardware programming tables.
- Lane definitions shown are for `LANE0`; similar lanes may exist elsewhere and must remain structurally consistent.

Study notes: read this as a register map, not executable logic. The most useful pattern is grouping by block prefix: `SUP_DIG` for supervisor/common PHY logic, `RAWCMN_DIG` for raw common/AON firmware and context controls, and `LANE0_DIG` for per-lane TX behavior. When tracing a driver write, locate the register macro family, identify the field mask and shift, then check whether the call preserves unrelated fields and whether status bits are polled after power/calibration actions.
