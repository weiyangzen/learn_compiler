# Chunk Research: chunk_d35fd3aaba61_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_d.h`
Line range: 9072-10084

## Scope

This chunk is the final portion of the generated AMD DCE 11.2 register-address header. It contains 1,011 `#define` constants plus the terminating `#endif /* DCE_11_2_D_H */`. The range starts in the middle of the `CMD_BUS_TX_CONTROL_LANE2` address group and then covers the rest of the Display Core PHY, PLL, display PLL, and DisplayPort transmitter address aliases through the end of the file.

The file is declarative only. It does not define functions, structs, enums, inline helpers, runtime branches, or storage. Each macro maps a symbolic register name to a numeric MMIO/register index used by AMDGPU display code and related generated register-mask headers.

## APIs And Register Families

- COMBOPHY TX lane aliases: the beginning of the chunk completes `CMD_BUS_TX_CONTROL_LANE2`, then defines `CMD_BUS_TX_CONTROL_LANE3`, `MARGIN_DEEMPH_LANE0..3`, `CMD_BUS_GLOBAL_FOR_TX_LANE0..3`, and `TX_DISP_RFU0..12_LANE0..3`. Each logical lane register has a base alias such as `mmMARGIN_DEEMPH_LANE0` and per-PHY aliases `mmDC_COMBOPHYTXREGS0_*` through `mmDC_COMBOPHYTXREGS7_*`.
- COMBOPHY common aliases: `COMMON_MAR_DEEMPH_NOM`, `COMMON_LANE_PWRMGMT`, `COMMON_TXCNTRL`, `COMMON_TMDP`, `COMMON_LANE_RESETS`, `COMMON_ZCALCODE_CTRL`, and `COMMON_DISP_RFU1..7`, each mirrored across `mmDC_COMBOPHYCMREGS0_*` through `mmDC_COMBOPHYCMREGS7_*`.
- COMBOPHY PLL aliases: `FREQ_CTRL0..3`, `BW_CTRL_COARSE`, `BW_CTRL_FINE`, `CAL_CTRL`, `LOOP_CTRL`, `DEBUG0`, `VREG_CFG`, `OBSERVE0`, `OBSERVE1`, `DFT_OUT`, `PLL_WRAP_CNTRL1`, and `PLL_WRAP_CNTRL`, each mirrored across `mmDC_COMBOPHYPLLREGS0_*` through `mmDC_COMBOPHYPLLREGS7_*`.
- Display PLL aliases: `PPLL_VREG_CFG`, `PPLL_MODE_CNTL`, `PPLL_FREQ_CTRL0..3`, `PPLL_BW_CTRL_COARSE`, `PPLL_BW_CTRL_FINE`, `PPLL_CAL_CTRL`, `PPLL_LOOP_CTRL`, `PPLL_REFCLK_CNTL`, `PPLL_CLKOUT_CNTL`, `PPLL_DFT_CNTL`, `PPLL_ANALOG_CNTL`, `PPLL_POSTDIV`, `PPLL_DEBUG0`, `PPLL_OBSERVE0`, `PPLL_OBSERVE1`, `PPLL_UPDATE_CNTL`, `PPLL_OBSERVE0_OUT`, `PPLL_STATUS_DEBUG1`, `PPLL_DEBUG_MUX_CNTL`, `PPLL_DIV_UPDATE_DEBUG`, and `PPLL_STATUS_DEBUG0`, mirrored across `mmDC_DISPLAYPLLREGS0_*` through `mmDC_DISPLAYPLLREGS2_*`.
- DisplayPort transmitter aliases: `DPCSTX_PHY_CNTL`, `DPCSTX_TX_CLOCK_CNTL`, `DPCSTX_TX_CNTL`, `DPCSTX_CBUS_CNTL`, `DPCSTX_REG_ERROR_STATUS`, `DPCSTX_TX_ERROR_STATUS`, `DPCSTX_PLL_UPDATE_ADDR`, `DPCSTX_PLL_UPDATE_DATA`, `DPCSTX_INDEX_MODE_ADDR`, `DPCSTX_INDEX_MODE_DATA`, `DPCSTX_DEBUG_CONFIG`, and `DPCSTX_TEST_DEBUG_DATA`, mirrored across `mmDPCSTX0_*` through `mmDPCSTX7_*`.
- `mmCOMP_EN_CTL` is a single standalone address at `0x9dc0` between the display PLL and DPCSTX groups.

## Address Pattern

The aliasing pattern is the main semantic content of this chunk. For many groups, the unqualified macro equals instance 0. For example, `mmDPCSTX_PHY_CNTL` and `mmDPCSTX0_DPCSTX_PHY_CNTL` both resolve to `0x48d0`, and `mmPPLL_VREG_CFG` and `mmDC_DISPLAYPLLREGS0_PPLL_VREG_CFG` both resolve to `0x1700`.

The eight COMBOPHY/DPCSTX instances use a repeated address stride. Instance 0 is in the `0x48xx` region, instance 1 in `0x49xx`, and instances 2-7 in the `0x9a..0x9d` region, typically separated by `0xa0` between adjacent PHY instances. TX lane addresses also encode lane position inside each instance: lane 0 uses the lower subrange, lane 1 adds `0x10`, lane 2 adds `0x20`, and lane 3 adds `0x30` relative to lane 0 for the same register family.

The display PLL group has only three instances, with bases around `0x1700`, `0x172a`, and `0x1754`. These are separate from the eight COMBOPHY PLL instances.

## Control Flow

There is no executable control flow in this range. Runtime behavior arises when other driver code includes this header and passes these macro values to register access helpers. Typical downstream control flow is expected to select a PHY, PLL, lane, or DPCSTX instance, then use the matching macro in MMIO read/write or field-update operations.

The only preprocessor control flow visible in this chunk is the final close of the file include guard. The guard opening and macro name are outside the requested range, while the final line closes `DCE_11_2_D_H`.

## State And Data Effects

The chunk directly mutates no state. Its constants define the addresses used to access display hardware state:

- TX lane state for command bus controls, deemphasis/margin settings, global TX lane configuration, and reserved-for-future/display lane slots.
- Common COMBOPHY state for lane power management, resets, transmitter control, calibration code control, and common reserved fields.
- PLL state for frequency, bandwidth, calibration, loop control, observation/debug outputs, wrap control, and display PPLL update/status/debug registers.
- DPCSTX state for DisplayPort PHY control, TX clock/control, CBUS, error status, indexed access, PLL update access, and debug data.

Because these are preprocessor constants, a bad value affects all call sites compiled against the header; there is no runtime validation in this file.

## Dependencies

- Consumers depend on this header for DCE 11.2 register addresses and typically pair it with sibling generated headers that define bit masks, shifts, and field names for the same registers.
- The naming convention depends on AMD display register block taxonomy: `DC_COMBOPHYTXREGS`, `DC_COMBOPHYCMREGS`, `DC_COMBOPHYPLLREGS`, `DC_DISPLAYPLLREGS`, and `DPCSTX`.
- The header depends on the surrounding include guard and any generated-file ordering before this chunk. Since this range ends the file, any later consumer visibility is controlled by the guard opened earlier.
- Runtime users are outside this chunk and are expected to include Linux/AMDGPU register access wrappers that interpret these constants as register offsets or indices.

## Risks And Invariants

- The first line of the chunk is not a group boundary. It begins with `mmDC_COMBOPHYTXREGS3_CMD_BUS_TX_CONTROL_LANE2`; the base alias and instances 0-2 for `CMD_BUS_TX_CONTROL_LANE2` are immediately before the requested range.
- Macro values must preserve alias equality between the unqualified macro and instance 0. Many downstream tables and register access patterns rely on this generated convention.
- Instance stride consistency is critical. A single transposed hex digit can redirect writes to another PHY, PLL, lane, or status register.
- The `TX_DISP_RFU*` and `COMMON_DISP_RFU*` names are reserved/opaque. Their bit-level semantics are not visible here, so callers should rely on authoritative masks and ASIC documentation before using them.
- The DPCSTX indexed and PLL-update address/data pairs must remain paired correctly. Swapping address and data constants would compile cleanly but break hardware access sequencing.
- This header has no type safety. All macros expand to integer literals, so accidental use of a COMBOPHY TX constant where a DPCSTX or PPLL constant is expected will not be caught by the compiler.
- The final `#endif` belongs to the file-level guard. Removing or moving it would affect inclusion of the entire generated header, not only this chunk.

## Unresolved Cross-Chunk References

- The chunk starts inside the `CMD_BUS_TX_CONTROL_LANE2` group; lines before 9072 define the group base and instances 0-2.
- The include guard opening, file banner, ASIC version context, and earlier DCE register families are outside this chunk.
- Bit-field definitions for these registers are not present in this `_d.h` address header; they should be in companion `_mask.h` or related generated headers.
- Actual read/write call sites that use these macros are outside this file and must be inspected to determine which registers are active in specific display, link-training, clock, or power-management paths.
- The generator or source register database that produced these constants is not visible here, so hardware meaning beyond names and address layout cannot be verified from this chunk alone.
