## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2 register field header. It defines preprocessor constants for register bit shifts and masks, mostly for C20 PHY receiver, lane PIPE message bus, and CR1 supervisor/MPLL control fields. The file is data-only: no functions, types, includes, or runtime logic are visible in this chunk.

Important symbol patterns:
- `C20_PHY_CR0_RAWLANEAONX_DIG_RX_*__*_SHIFT` and `*_MASK`: 16-bit RX calibration/adaptation controls, status, DCC/IQ calibration banks, signal detect, override input/output, and PMA override fields.
- `C20_PHY_LANE0_PIPE0_UPCSLANE_PIPE_LPC_PHY_*` and `C20_PHY_LANE1_PIPE0_UPCSLANE_PIPE_LPC_PHY_*`: 8-bit lane/PIPE control fields for RX margining, elastic buffer, RX/TX controls, VDR indirect read/write address/data, custom SERDES/HDMI rate, TX EQ override, recalibration, and deskew.
- `C20_PHY_CR1_SUP_DIG_*`: CR1 supervisor digital fields for IDCODE, refclk overrides, MPLLA/MPLLB dividers, HDMI mode, PLL/SSC override and ASIC inputs, rtune status/configuration, clock/reset timing, MPLL power/calibration/tuning/status.

Dependencies are implicit: consumers must combine these macros with register address definitions from nearby ASIC register headers and with AMDGPU/DCN register access helpers. The naming convention suggests generated hardware register descriptions where `SHIFT` gives the bit offset and `MASK` gives the already-positioned mask.

Integration role: this header supports low-level display/PHY programming in the AMD DRM driver. Code can use these constants to safely compose, extract, or update bitfields when configuring link training, DisplayPort/HDMI/FRL PHY rates, PLLs, signal detection, RX adaptation, calibration banks, and test/override paths.

Risks:
- The chunk begins mid-macro and ends mid-definition, so the full file context, include guards, address macros, and remaining register definitions are unavailable here.
- These values are hardware ABI-like constants; incorrect masks/shifts can silently misprogram PHY registers.
- Many fields are reserved. Callers should preserve reserved bits during read-modify-write operations unless hardware documentation says otherwise.
- Lane0 and Lane1 sections are duplicated with lane-specific prefixes; copy/paste mistakes across lanes would be hard to detect at compile time.

Study notes:
- Most CR0 RAWLANEAONX RX fields are 16-bit masks ending in `L`; lane PIPE fields are mostly 8-bit masks.
- Repeated banked structures appear for calibration/adaptation banks `0` through `3`, with consistent field layouts.
- Override registers usually pair a value bit/field with an override-enable bit/field.
- PLL/SSC configuration splits large values across multiple registers, for example step size and peak fields with high/low portions.
