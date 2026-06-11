## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`

Partial generated-style AMDGPU register bitfield header for DPCS 3.1.4 display PHY/control blocks. This chunk defines `#define` constants for register field shifts and masks, ending the header with `#endif`. There is no executable logic, only C preprocessor symbols used by driver code to compose, extract, or test MMIO register fields.

Important symbol groups visible here:

- `RDPCSTX1_*`, `RDPCSTX2_*`: DisplayPort/PHY TX register fields for lane byte ordering, FIFO enable/start, soft reset, clock gating, interrupt status/masking, PLL update override/data, CR address/data, SRAM control, DPALT control, PHY reset/power, lane reset/disable/data/req/ack, termination/inversion/rate/width/P-state, MPLL/SSC/fuse values, and generic bus fields.
- `DPCSSYS_CR1_*`, `DPCSSYS_CR2_*`: 16-bit CR address/data access fields for RDPCS TX control-register windows.
- `RDPCSPIPE0_*`, `RDPCSPIPE1_*`: pipe-level DPALT state fields such as `RDPCS_PHY_DPALT_DP4`, disable, and disable acknowledgment.
- `DCIO_UNIPHY2_*`, `DCIO_UNIPHY3_*`, `DCIO_UNIPHY4_*`: repeated reserved UNIPHY macro control registers `0..57`, each exposing a full 32-bit reserved field.
- `PWRSEQ0_*`, `PWRSEQ1_*`: panel/backlight power-sequencing GPIO, state, delay, ref-divisor, PWM, register-lock, and spare fields.

Dependencies are implicit: consumers need the companion register-address header and AMDGPU register access macros/helpers that apply these `_SHIFT` and `_MASK` constants. This file itself depends only on the C preprocessor and fixed-width register layout conventions; constants use `L` suffixes for long integer literals.

Integration role: it is ABI/hardware-contract data for low-level DRM AMD display code. The naming convention encodes address block, register, and field, allowing common macros to set fields without hard-coding bit positions in driver implementation. The duplicated `PWRSEQ0/1`, `RDPCSPIPE0/1`, and UNIPHY2/3/4 patterns suggest per-instance hardware blocks.

Risks:

- Any incorrect mask/shift can silently corrupt unrelated hardware bits.
- Fields named `*_MASK_MASK`, such as interrupt mask fields, are mechanically valid but easy for humans to misread.
- Reserved full-width UNIPHY fields should be treated carefully; writing reserved registers can have hardware-specific side effects.
- This chunk starts mid-file, so earlier include guards, address definitions, and related instances are not visible.
- The leading fragment `F000L` indicates the chunk begins in the middle of a previous macro/value.

Study notes: read this as generated register metadata, not hand-authored logic. Pair each `*_MASK` with its matching `*_SHIFT`; multi-bit fields are identified by masks wider than one bit, while one-bit controls use single-bit masks. For behavioral understanding, search consumers of symbols like `RDPCSTX2_RDPCSTX_CNTL__RDPCS_TX_SOFT_RESET_MASK`, `PWRSEQ0_BL_PWM_CNTL__BL_PWM_EN_MASK`, and `RDPCSTX2_RDPCSTX_PHY_CNTL6__RDPCS_PHY_DPALT_DISABLE_MASK` in driver code.
