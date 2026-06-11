## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`

This chunk is a generated-style AMD DRM ASIC register bitfield header. It defines C preprocessor constants for register field shifts and masks in the DPCS/DCIO display subsystem, especially GPIO/DDC/AUX/HPD controls and RDPCS transmitter/PHY controls. The view is partial: it begins mid-definition and ends mid-mask, so file guards, includes, and later fields are not visible.

Important symbols are all `#define` constants following the pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Major visible register groups:

- `DC_GPIO_GENERIC_*`: generic GPIO A-G mask, output/input, enable, receive, pull-down disable, and drive strength fields.
- `DC_GPIO_DDC1_*` through `DC_GPIO_DDC5_*`, plus `DC_GPIO_DDCVGA_*`: DDC/I2C clock/data pad masks, pull-down enables, receive bits, AUX pad mode/polarity, hardware pull-down allowance, and drive strength.
- `DC_GPIO_GENLK_*`: genlock clock/vsync and swaplock GPIO masks/enables/status.
- `DC_GPIO_HPD_*`: hot-plug detect GPIO masks, enables, Schmitt/slew/spare controls, and input/output bits for HPD1-HPD6.
- `DC_GPIO_PWRSEQ0_EN` / `DC_GPIO_PWRSEQ1_EN`: panel power/backlight sequencing GPIO routing to OTG vsync/generic GPIO.
- `DC_GPIO_PAD_STRENGTH_*`, `DC_GPIO_AUX_CTRL_0` through `_5`, `PHY_AUX_CNTL`, `AUXI2C_PAD_ALL_PWR_OK`: pad electrical tuning, AUX/DDC mode selection, spike rejection, bias/resistance controls, AUX polarity/swap/hysteresis/VOD tuning, and AUX/I2C PHY power-good status.
- `RDPCSTX0_*` and `RDPCSTX1_*`: repeated RDPCS transmitter control blocks for two transmitters, covering resets, FIFO enable/start/delay, clock gating/status, interrupts, CR address/data access, SRAM power, DP-alt control, PHY reset/power, lane reset/disable/ready/request/ack, lane termination/invert/rate/width, MPLL fractional/SSC/divider controls, fuse/equalization fields, and generic PHY debug buses.
- `DPCSSYS_CR0_DPCSSYS_CR_ADDR/DATA`: 16-bit CR address/data access fields.
- `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED0..57`: full 32-bit reserved register masks for UNIPHY1 macro control reserved slots.

Dependencies are purely textual/preprocessor-level. No functions, types, includes, or runtime logic are visible. Consumers are expected to combine these constants with register offsets from companion ASIC headers and register read/modify/write helpers elsewhere in the AMD DRM display driver.

Integration role: this header is ABI/binary-tooling relevant because each mask and shift encodes hardware register layout. Driver code uses these constants to program display PHYs, AUX/DDC pads, HPD detection, link power/reset sequencing, and DP/HDMI PHY transmitter state. The duplicated `RDPCSTX0_` / `RDPCSTX1_` definitions indicate per-instance register blocks with identical field layouts but distinct macro prefixes.

Risks:

- The file is likely generated from hardware specs; manual edits are high risk because a single incorrect shift or mask can corrupt unrelated register bits.
- Many masks touch high bits, including `0x80000000L` and `0xFFFFFFFFL`; signedness can matter if code stores them in signed `long` or uses non-32-bit assumptions.
- Some fields have similar names ending in `_MASK_MASK`, such as interrupt mask fields; these are not typos in context but can be confusing when writing code.
- Reserved/full-width fields such as `UNIPHY_MACRO_CNTL_RESERVED_MASK` and scratch/spare registers should not be treated as safe writable space without hardware documentation.
- The chunk boundary truncates the first and last definitions, so no conclusions should be drawn about surrounding syntax completeness.

Study notes: read this file as a register map, not as algorithmic code. Group macros by register prefix, then verify field width by comparing `SHIFT` to the corresponding `MASK`. For RDPCS blocks, compare `RDPCSTX0_` and `RDPCSTX1_` side by side; visible fields are structurally mirrored, which is useful when tracing per-link display PHY programming.
