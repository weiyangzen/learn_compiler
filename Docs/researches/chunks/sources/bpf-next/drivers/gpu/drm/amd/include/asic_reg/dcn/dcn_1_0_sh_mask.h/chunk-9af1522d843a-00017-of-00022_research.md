## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`

Partial view of a generated ASIC register-definition header for AMD DCN 1.0 display hardware. This chunk is entirely preprocessor data: `__SHIFT` and `..._MASK` macros that describe bitfields inside MMIO registers. The chunk starts mid-definition (`SP6_SEND_MASK`), so the first register group is incomplete.

Purpose and important symbols:
- `DP6_DP_SEC_CNTL[2-7]`, `DP6_DP_DB_CNTL`, `DP6_DP_MSA_VBID_MISC` describe DisplayPort secondary-packet scheduling/state, double-buffer control, and MSA/VBID override bits for a DP6 block.
- `DC_GENERICA/B`, `DC_REF_CLK_CNTL`, `DC_GPIO_DEBUG` define display clock/debug muxing and GPIO debug selection.
- `UNIPHY[A-G]_LINK_CNTL` and `UNIPHY[A-G]_CHANNEL_XBAR_CNTL` expose per-link PHY controls: frequency-change trigger, pixel-valid reset, lane inversion, stagger delay, HPD mask, channel crossbar source, and link enable.
- `DCIO_*` groups cover broader display-IO plumbing: write-command delays, pinstraps, DVO/VIP config, soft reset, DPHY lane select, TX/RX interrupt status, semaphores, and USB-C DP flip selection.
- `LVTMA_PWRSEQ_*` and `BL_PWM_*` define LVTM power sequencing and backlight PWM timing/locking fields.
- `UNIPHY_IMPCAL_*`, `AUXP_IMPCAL`, `AUXN_IMPCAL`, `DCIO_IMPCAL_CNTL*` define impedance-calibration control/status for multiple PHY links and AUX paths.
- `DC_GPIO_*` groups define mask/A/EN/Y/pad-strength control for generic GPIOs, DDC/AUX/I2C pads, HPD, sync, power-sequencing pins, genlock, I2S/SPDIF, and related analog tuning.
- Tail sections like `DAC_MACRO_CNTL_RESERVED*` and `DCIO_UNIPHY0_UNIPHY_MACRO_CNTL_RESERVED*` are opaque reserved-register aliases, likely emitted for completeness by the register-generation flow.

Dependencies and integration role:
- This header is not executable logic; it is consumed by AMD DRM display code alongside register address headers and register read/modify/write helpers.
- The naming convention implies code composes values with `MASK` + `SHIFT` pairs when programming hardware registers. `addressBlock:` comments map macros to hardware IP blocks and help correlate them with corresponding register-offset headers.
- The large repeated families (`UNIPHYA` through `UNIPHYG`, `DDC1` through `DDC6`) indicate shared driver logic can target multiple instances by selecting different register addresses while reusing the same field semantics.

Risks:
- Because the file is generated and dense, manual edits are high-risk; one wrong bitfield silently programs the wrong hardware behavior.
- The repeated near-identical macro families make copy/paste mistakes hard to spot in driver code.
- Reserved fields/registers should not be interpreted semantically without vendor documentation.
- Since this is only a chunk, any conclusions about completeness, include guards, or related helper macros would be speculative.

Study notes:
- Treat this as a hardware ABI surface: stable names matter more than style.
- For reverse-tracing behavior, start from a runtime register write in DRM DC code, then resolve the register offset in the matching address header and the bitfield here.
- The highest-value clusters in this chunk are the DP secondary-packet controls, UNIPHY link/xbar controls, GPIO/DDC/AUX/HPD pad control, and LVTM/PWM sequencing, because those correspond directly to link bring-up, panel power, and hotplug behavior.
