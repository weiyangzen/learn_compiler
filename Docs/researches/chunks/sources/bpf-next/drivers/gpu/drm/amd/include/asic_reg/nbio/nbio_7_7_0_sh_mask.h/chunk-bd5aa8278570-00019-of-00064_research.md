## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register bitfield header for NBIO/NBIF 7.7.0. It defines `#define` constants for register field shifts and masks, used by driver code to compose, extract, or clear MMIO/SMN register values without hard-coded bit arithmetic.

Important symbol groups visible here:

- SMN master controls: `SMN_MST_CNTL0`, `SMN_MST_EP_CNTL1`, `SMN_MST_EP_CNTL2`, and the tail of `SMN_MST_EP_CNTL5`, covering arbitration, posted-mask enables, multi-transaction-ID disables, and endpoint/PF-specific error-response behavior.
- BIF/NBIF error logging: repeated `BIF_ATOMIC_ERR_LOG_DEVx_Fy` fields log unsupported atomic conditions and provide paired `CLEAR_*` bits at offsets `0x10`-`0x13`; `BIF_DMA_MP4_ERR_LOG`, `BIF_PASID_ERR_LOG`, `BIF_PASID_ERR_CLR`, and `BIFC_BME_ERR_LOG_HB` expose additional DMA/PASID/BME fault state and clear paths.
- Interrupt and reset status/mask registers: `BIF_INST_RESET_INTR_STS/MASK`, `BIF_PF_FLR_INTR_STS/MASK`, `BIF_D3HOTD0_INTR_STS/MASK`, `BIF_POWER_INTR_STS/MASK`, and `BIF_PF_DSTATE_INTR_STS/MASK` use device/function-indexed bitmaps.
- Reset controls: `HARD_RST_CTRL`, `SELF_SOFT_RST`, `SELF_SOFT_RST_2`, `BIF_GFX_DRV_VPU_RST`, `BIF_RST_MISC_CTRL*`, per-function `DEV*_PF*_FLR_RST_CTRL`, `BIF_PF_FLR_RST`, and `DEV*_PF*_D3HOTD0_RST_CTRL` define hard, soft, link, FLR, D3hot-to-D0, sticky, and private/config reset enables.
- Power/clocking and wake: `NBIF_MGCG_CTRL_LCLK`, `NBIF_DS_CTRL_LCLK`, `BIFC_EARLY_WAKEUP_CNTL`, `NBIF_PWRBRK_REQUEST`, and D-state value registers expose clock gating, deep-sleep timers, wake behavior, and per-PF D-state target/ack fields.
- Virtual-wire controls: `NBIF_VWIRE_CTRL`, `NBIF_SMN_VWR_*`, `NBIF_SDP_VWR_*`, including low 0-31 and high 32-45 bit sets for disable, reset-default-reverse, diff-detect-default-reverse, trigger, and write-trigger control.
- Flow-control/performance fields: `BIF_GMI_WRR_WEIGHT*`, `BIFC_*_POOLCRED_ALLOC`, `DISCON_HYSTERESIS_HEAD_CTRL`, `BIFC_PCIE_BDF_CNTL*`, and `BIFC_PERF_CNT_*_H16BIT`.

Dependencies are purely preprocessor-level: this file contributes constants and has no functions, types, includes, or executable logic in the visible chunk. The integration role is hardware ABI glue: consumers must pair these masks/shifts with the corresponding register-address header and AMDGPU register access helpers.

Risks: bit definitions are hardware-contract values, so typo-level changes can silently corrupt MMIO programming. Repeated per-device/per-PF patterns invite copy/paste mistakes, especially where supported PF counts differ: Dev0 often has PF0-PF7, Dev1 sometimes PF0-PF1 or PF0-PF7 depending on register, and Dev2 often PF0-PF6/PF7 depending on field. The chunk begins mid-definition and ends with a truncated `BIF_DEV1_PF0_DSTATE_VALUE` mask line, so this is not a complete file view.

Study notes: recognize the naming convention as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Multi-bit fields use masks wider than one bit, e.g. `*_DSTATE_TGT_VALUE_MASK 0x00000003L`, `*_GRACE_TIMEOUT_MASK 0x001C0000L`, while many endpoint/function controls are one-bit bitmap entries. Clear/status pairs often place status bits in the low halfword and clear bits in the high halfword.
