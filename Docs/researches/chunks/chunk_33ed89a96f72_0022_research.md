# Chunk Research: chunk_33ed89a96f72_0022

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`
Line range: 51251-53620

## Scope

This chunk is a generated AMD DPCS 3.1.4 register field mask/shift header segment. It contains preprocessor constants only: `#define` entries for register field `__SHIFT` values and matching `_MASK` bit masks. There are no C functions, structs, enums, runtime branches, or direct register accesses in the chunk.

The first visible lines continue a `DC_GPIO_GENERIC_MASK` register definition that began before line 51251. The final visible line starts `RDPCSTX1_RDPCS_TX_PLL_UPDATE_ADDR_OVRRD` and only exposes the first shift define, so that register definition continues after line 53620.

## API Surface

The exported API is the macro naming convention used by AMD display code:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit position for a field.
- `<REGISTER>__<FIELD>_MASK` gives the field mask in a 32-bit register value.

Major visible register families:

- `DC_GPIO_GENERIC_*`: generic GPIO A-G mask, output/input value, enable, and receive/pull-down/strength fields.
- `DC_GPIO_DDC{1..5}_*` plus `DC_GPIO_DDCVGA_*`: DDC clock/data mask, pad power-down, receive, AUX pad mode/polarity, hardware pull-down enable, strength, A/EN/Y fields.
- `DC_GPIO_GENLK_*`: genlock clock, vsync, and swaplock A/B mask, A/EN/Y fields.
- `DC_GPIO_HPD_*`: HPD1-HPD6 mask, A/Y fields, enable fields, schmitt/slew/spare/select fields.
- `DC_GPIO_PWRSEQ{0,1}_EN`, `DC_GPIO_PAD_STRENGTH_{1,2}`, `PHY_AUX_CNTL`, `DC_GPIO_TX12_EN`, `DC_GPIO_RXEN`, `DC_GPIO_PULLUPEN`, `DC_GPIO_AUX_CTRL_{0..5}`, and `AUXI2C_PAD_ALL_PWR_OK`: pad routing, RX/pull-up enables, AUX termination/swaps/tuning/I2C controls, and PHY power-ok status.
- `RDPCSTX0_*`: full register field set for the first RDPCS transmitter block in `addressBlock: dpcssys_dpcs0_rdpcstx0_dispdec`.
- `DPCSSYS_CR0_*`: CR address/data fields for the DPCS system CR block.
- `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED{0..57}`: reserved macro control registers, each represented as a whole-register reserved field.
- `RDPCSTX1_*`: matching field set for the second RDPCS transmitter block in `addressBlock: dpcssys_dpcs0_rdpcstx1_dispdec`, ending mid-definition at `RDPCSTX1_RDPCS_TX_PLL_UPDATE_ADDR_OVRRD`.

The `RDPCSTX0_*` and `RDPCSTX1_*` blocks expose nearly parallel register APIs for two transmitter instances. They include control, clock, interrupt, PLL update data, CR address/data, SRAM control, scratch/spare, PHY control 0-17, fuse fields, RX load values, DMCU DPALT reserved controls, DPALT driver access control, lane byte order control, and PLL update override fields.

## Control Flow

There is no executable control flow in this chunk. Any control semantics are encoded in field names for downstream driver code to use when composing register values. Examples include:

- Reset and enable sequencing fields such as `RDPCS_CBUS_SOFT_RESET`, `RDPCS_SRAM_SOFT_RESET`, `RDPCS_TX_SOFT_RESET`, `RDPCS_TX_FIFO_EN`, and `RDPCS_TX_FIFO_START`.
- Handshake/status fields such as `RDPCS_TX_PLL_UPDATE_REQ`, `RDPCS_TX_PLL_UPDATE_PENDING`, `RDPCS_PHY_RTUNE_REQ`, `RDPCS_PHY_RTUNE_ACK`, `RDPCS_PHY_DP_TXn_REQ`, `RDPCS_PHY_DP_TXn_ACK`, and clock-on/status fields.
- Interrupt event, clear, and mask fields in `RDPCSTX{0,1}_RDPCSTX_INTERRUPT_CONTROL`.
- DPALT access/blocking fields such as `RDPCS_DMCU_DPALT_DIS_BLOCK_REG`, `RDPCS_ALLOW_DRIVER_ACCESS`, and `RDPCS_DRIVER_ACCESS_BLOCKED`.

The implied runtime flow belongs to callers: select a register instance, clear/set masked fields using these constants, then perform MMIO reads/writes through AMDGPU/DC register helper layers outside this header.

## State Model

The chunk models hardware register state as 32-bit bitfields. It defines bit positions and masks for:

- GPIO state: generic, DDC, VGA DDC, genlock, swaplock, HPD, backlight/power sequence, RX enable, pull-up enable, pad strength, and AUX/I2C electrical tuning.
- AUX/DDC pad state: pad mode, polarity, RX selection, termination enable, lane polarity swap, hysteresis, voltage output tuning, I2C mode, and 1.2V enable bits.
- RDPCS transmitter state: resets, FIFO lane enables, lane bit/byte order, clock gates/enables/status, interrupt events and masks, PLL update fields, CR mailbox address/data, SRAM power state, scratch/spare state, and PHY power/reset/status.
- PHY lane state: per-lane TX reset/disable/clock-ready/data-enable/request/ack, voltage swing/equalization/training controls, loopback controls, lane rates/widths, detect-RX request/result, MPLLB fractional/SSC/divider/calibration controls, fuses, DCO tuning, RX load values, and generic in/out buses.
- DPALT state: reserved DMCU DPALT mirror/control fields and driver access gating.

The state definitions are declarative. They do not specify reset defaults, access permissions, read/write side effects, polling requirements, or ordering constraints.

## Dependencies

Direct dependencies in the chunk are minimal:

- The macros depend on the encompassing header guard and preceding/following generated content in `dpcs_3_1_4_sh_mask.h`.
- They are intended to pair with register address macros from the corresponding `dpcs_3_1_4_offset.h` or related ASIC register headers, though those addresses are not visible in this chunk.
- Runtime use depends on AMDGPU/DC register helper macros and MMIO accessors that combine address, mask, and shift constants.
- Field names mirror hardware register specifications for DPCS, DCIO UNIPHY, GPIO, AUX/DDC, HPD, and RDPCS transmitter blocks.

There are no includes, type references, function calls, or data dependencies inside the visible lines.

## Risks

- This is generated hardware interface data; hand edits can silently break register programming if a mask, shift, instance prefix, or reserved field name diverges from the hardware spec.
- Several fields have semantically active names despite being only constants, including reset, clock gate, interrupt clear, power, and DPALT access bits. Misuse by callers can leave PHY lanes, FIFOs, or AUX/DDC pads in invalid states.
- Repeated `RDPCSTX0_*` and `RDPCSTX1_*` definitions are structurally similar. Copy/paste or generation drift between instances would be hard to catch by ordinary compilation if names remain valid but bit positions differ incorrectly.
- Field names ending in `_MASK` appear both as field names and as generated mask suffixes, producing identifiers such as `...__RDPCS_REG_FIFO_ERROR_MASK_MASK`. Consumers must distinguish the hardware field named `*_MASK` from the generated `_MASK` macro suffix.
- The chunk provides no reset values, access mode metadata, volatility semantics, or documentation of read-to-clear/write-one-to-clear behavior. Callers must rely on higher-level driver knowledge and hardware documentation.
- The line range begins and ends mid-register-definition, so a chunk-only reader cannot fully validate boundary register completeness.

## Unresolved Cross-Chunk References

- `DC_GPIO_GENERIC_MASK` starts before this chunk. Line 51251 begins at `DC_GPIO_GENERICA_PD_DIS__SHIFT`, so the preceding chunk likely contains the register comment and `DC_GPIO_GENERICA_MASK__SHIFT`.
- Register address definitions for all visible register names are outside this `_sh_mask.h` chunk, likely in generated offset headers.
- Downstream consumers that apply these masks and shifts are outside this header and must be consulted to understand actual programming order, locking, polling, and side effects.
- The `addressBlock: dpcssys_dcio_dcio_uniphy0_dispdec` marker is visible, but this chunk does not show any `UNIPHY0` reserved macro control definitions before the subsequent `RDPCSTX0` block.
- The `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED0..57` whole-register reserved block has no semantic detail in this chunk beyond the field width.
- `RDPCSTX1_RDPCS_TX_PLL_UPDATE_ADDR_OVRRD` begins at line 53619, but its mask and any following `RDPCSTX1_RDPCS_TX_PLL_UPDATE_DATA_OVRRD` definitions continue after line 53620.
