# Chunk Research: chunk_7dc07584b8b0_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h`
Line range: 4794-7215

## Scope and Role

This chunk is the tail of the AMD DPCS 3.1.4 offset header. It contains generated-style C preprocessor constants only: symbolic register-offset macros for the CR2 PHY/register-indirect namespace and display-decoded `reg*` offsets for DCIO, RDPCS TX, DPCSSYS CR, UNIPHY reserved macro-control ranges, and panel power sequencing.

The requested range starts mid-family at the end of `ixDPCSSYS_CR2_LANE3` receive-stat/analog-transmit offsets and ends at the file's `#endif`. Earlier line ranges define preceding CR0/CR1 and early CR2 register families; this slice completes CR2 raw/common/lane mappings and then exposes display-decoded register aliases with `_BASE_IDX` metadata.

## Visible API Surface

- `ixDPCSSYS_CR2_LANE3_*` tail offsets cover lane 3 RX statistic counters/control, match controls, stat stop, digital-to-analog TX override outputs, analog TX override/power/measurement registers, term-code controls, DCC DAC registers, ATB registers, and reserved TX registers. The chunk begins at `STAT_CNT_3`, so earlier lane 3 register definitions are outside this slice.
- `ixDPCSSYS_CR2_RAWCMN_*` offsets define the CR2 raw common block from `0x2000` through `0x2040`. Visible groups include common control, MPLLA/MPLLB override and spread-spectrum controls, lane FSM operation extension, MPLL state control, TX calibration code, SRAM init done, OCLA, support analog override, PCS/raw and firmware ID codes, AON common RTUNE RX/TXDN/TXUP values 0-7, AON common SRAM block config, power-gating/support/resistance override inputs/outputs, VREF stats, reference-range override, and miscellaneous config.
- `ixDPCSSYS_CR2_RAWLANE0` through `RAWLANE3` each expose a repeated 125-register digital raw lane map. The repeated set includes PCS transfer TX/RX override inputs/outputs, PCS inputs/outputs, RX adaptation ACK/FOM, TX pre/main/post direction, lane number, reserved slots, ATE override, RX EQ and phase calibration controls, FSM override/status/fast calibration/adaptation registers, IRQ request/clear/mask registers, AUX/ATE/test hooks, RX/TX status and override registers, and late PCS/ATE overrides.
- `ixDPCSSYS_CR2_RAWAONLANE0` through `RAWAONLANE3` each expose an 82-register always-on analog lane map. The repeated set includes AFE attenuation and reference controls, RX power/override, CDR controls/status, DFE tap/gain/rate controls, PI offset and loopback controls, RX status/lock/ALT bus/ATB measurement registers, TX override/power/ATB/DCC/term/equalization registers, and TX DCC configuration.
- `ixDPCSSYS_CR2_RAWAONLANEX` and `ixDPCSSYS_CR2_RAWLANEX` provide lane-X/broadcast-style versions of the always-on and raw lane maps, using high address ranges `0x7000+` and `0xe000+`.
- `ixDPCSSYS_CR2_SUPX_*` defines a shared/broadcast support block with ID code, reference-clock overrides, MPLLA/MPLLB divider/HDMI/SSC/charge-pump overrides, ASIC input mirrors, lane override inputs, AON common tuning and power/resistance/reference controls, AFE/DFE shared controls, regulator/PLL controls, reference and ATB controls, and analog override outputs.
- `ixDPCSSYS_CR2_LANEX_*` defines a shared/broadcast lane-X register group, covering ASIC lane/TX/RX override/mirror registers, TX power-state and DCC controls, RX stat/match controls, analog TX override/status registers, lane analog TX/RX controls, AFE attenuation/reference, RX power/override, CDR, DFE, PI, loopback, ATB, and RX measurement/status offsets.
- `regDC_*`, `regDCIO_*`, `regUNIPHY*`, `regINTERCEPT_STATE`, `regPHY_AUX_CNTL`, and `regAUXI2C_PAD_ALL_PWR_OK` expose display-decoded DCIO/chip offsets. These include generic DC registers, DCIO clock/ref-clock/write-command delay/soft reset, UNIPHYA-C link and channel crossbar controls, UNIPHYD/E channel crossbar controls, pin straps, intercept state, backlight PWM frame-start display select, GSL genlock/swaplock pad controls, GPIO generic/DDC/AUX/DDC power controls, DDC pad control, PHY AUX control, and AUX/I2C pad power-ok status.
- `regRDPCSTX0`, `regRDPCSTX1`, and `regRDPCSTX2` each expose the same 80 macro definitions: register offset plus `_BASE_IDX` for RDPCS TX control, clock, interrupt, PLL update data, CR address/data, SRAM control, scratch/spare, CNTL2, DMCU DPALT block/control registers, PHY control 0-17, PHY fuse 0-3, PHY RX load value, CNTL3, and PLL update address/data override registers.
- `regDPCSSYS_CR0`, `regDPCSSYS_CR1`, and `regDPCSSYS_CR2` expose display-decoded CR indirect address/data register aliases. Each maps `DPCSSYS_CR_ADDR` and `DPCSSYS_CR_DATA` to the corresponding RDPCS TX CR address/data offsets for that instance.
- `regRDPCSPIPE0_RDPCSPIPE_PHY_CNTL6` and `regRDPCSPIPE1_RDPCSPIPE_PHY_CNTL6` expose one pipe PHY control register each, with matching `_BASE_IDX`.
- `regDCIO_UNIPHY1` through `regDCIO_UNIPHY4` expose repeated `UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED57` offset pairs. `dpcssys_dcio_dcio_uniphy0_dispdec` is named in comments but has no visible macros in this chunk.
- `regPWRSEQ0_*` and `regPWRSEQ1_*` expose panel/backlight power-sequencer register offsets plus `_BASE_IDX`: GPIO enable/control/mask/data, panel power-sequence control/state/delay/reference-divider registers, backlight PWM control/period/group lock registers, and spare registers.

## Control Flow

There is no executable control flow in this chunk. Including code consumes these macros as compile-time constants when issuing MMIO or indirect register reads/writes.

The implied access flows are hardware sequences, not C logic:

1. CR2 raw/common/lane macros are used as offsets into the DPCS CR-indirect address/data path.
2. `regDPCSSYS_CR{0,1,2}_DPCSSYS_CR_ADDR` and `*_DATA` provide display-decoded aliases for the indirect CR address/data registers.
3. RDPCS TX consumers configure TX control, clocks, PLL-update, CR access, SRAM, PHY control, fuses, DPALT, and override registers per instance.
4. DCIO/GPIO/AUX/DDC/UNIPHY/PWRSEQ consumers use the `reg*` display-decoded offsets with `_BASE_IDX 2` in the normal AMD display register-access helper path.

## State Model

- All state is hardware register state. This header does not allocate storage, define structs, or implement functions.
- `ixDPCSSYS_CR2_*` names are indirect-register offsets, not display-decoded MMIO register names.
- `reg*` names are display-decoded register offsets and most are immediately paired with `<name>_BASE_IDX` constants. In this range, visible `_BASE_IDX` values are consistently `2`.
- Repetition is a central state-model feature:
  - CR2 raw digital lane maps repeat across lane 0, 1, 2, 3, and lane-X.
  - CR2 always-on analog lane maps repeat across AON lane 0, 1, 2, 3, and AON lane-X.
  - RDPCS TX maps repeat across TX0, TX1, and TX2.
  - UNIPHY reserved macro-control blocks repeat across UNIPHY1-4.
  - PWRSEQ maps repeat across PWRSEQ0 and PWRSEQ1.
- Address ranges encode instance spacing. Examples visible in this slice include raw lanes at `0x3000`, `0x3100`, `0x3200`, `0x3300`, lane-X at `0xe000`, AON lanes at `0x4000` through `0x4300`, AON lane-X at `0x7000`, and support/lane-X groups at `0x8000`/`0x9000`.

## Dependencies

- Depends on normal C preprocessor inclusion and the include guard opened earlier in the file; this chunk closes it with `#endif` at line 7215.
- Consumers depend on AMDGPU display register helper conventions that distinguish `ix...` indirect offsets from `reg...` display-decoded offsets and use matching `_BASE_IDX` macros.
- Bitfield interpretation is not in this file. Callers need companion shift/mask headers, hardware tables, or driver register programming code to know which bits inside each offset are meaningful.
- The register names imply dependencies on display hardware blocks: DPCS CR2 PHY/PCS, RDPCS TX, DCIO GPIO/DDC/AUX, UNIPHY, panel power sequencing, and backlight PWM.

## Risks and Edge Cases

- The chunk begins in the middle of `ixDPCSSYS_CR2_LANE3_DIG_RX_STAT_*`; any generated report or parser treating this range as a complete lane 3 family would miss earlier lane 3 offsets.
- The `dpcssys_dcio_dcio_uniphy0_dispdec` address block comment is visible but empty in this range. A block-aware parser must tolerate address-block comments with no following macros before the next block.
- Many repeated families differ only by instance number and address base. Manual edits would be high risk: a one-digit instance/address mismatch can silently direct register access to the wrong lane, TX, UNIPHY, or power sequencer.
- `regDPCSSYS_CR*_DPCSSYS_CR_ADDR/DATA` aliases share offsets with the corresponding `regRDPCSTX*_RDPCS_TX_CR_ADDR/DATA` definitions. This is intentional aliasing, but duplicate-offset validators must account for it.
- `regDCIO_UNIPHY*_UNIPHY_MACRO_CNTL_RESERVED*` names provide no semantic bit meaning. Any driver logic using these registers needs external documentation or companion masks before changing values safely.
- All visible `reg*` `_BASE_IDX` values are `2`; generated access code that assumes another base index would address the wrong register space.
- The final line is `#endif`, so adding generated text after this chunk without preserving guard structure would break or leak definitions.

## Unresolved Cross-Chunk References

- The first visible macros are the tail of a lane 3 RX-stat/analog-TX group; earlier `ixDPCSSYS_CR2_LANE3_*` definitions are in the preceding chunk.
- Companion bitfield definitions for these offsets are outside this file, likely in a related `*_sh_mask.h` header.
- CR0 and CR1 indirect offset families are mostly defined before this chunk; this range only includes CR0/CR1 display-decoded CR address/data aliases and CR2-heavy raw/broadcast groups.
- Any code-level consumers of these macros are outside this header, so this chunk alone cannot determine which offsets are actively used, write-only, read-only, reserved, or firmware-owned.
