## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`

This chunk is a generated-style AMD GPU register field header for DPCS 3.1.4. It defines preprocessor constants for bit shifts and masks used to access 16-bit hardware register fields. The visible region covers late `RAWLANE2`, most/all of `RAWLANE3`, and the beginning of `RAWAONLANE0` through `RAWAONLANE2`.

Important symbols are all `#define`s following the pattern:

- `DPCSSYS_CR1_<block>__<field>__SHIFT`
- `DPCSSYS_CR1_<block>__<field>_MASK`

The visible `RAWLANE3` definitions describe PCS/PMA lane control, override, status, calibration, IRQ, and FSM fields. Notable groups include TX/RX PCS override and input/output registers, ATE override registers, RX adaptation/FOM/status fields, FSM fast-calibration flags, IRQ status/clear/mask registers, PMA override paths, TX/RX clock/control registers, and lane transceiver mode controls.

The `RAWAONLANE*` sections are repeated per always-on lane. They expose adaptation values such as `IQ_ADPT_VAL`, `ATT_ADPT_VAL`, `VGA_ADPT_VAL`, `CTLE_*`, `DFE_TAP*`, slicer controls, common calibration status, fast-calibration flags, MPLL disable controls, signal-detect controls, DCC calibration codes, firmware config words, and lane transceiver mode fields. Many entries only expose reserved upper bits in this chunk, indicating either fields omitted elsewhere or reserved-only register definitions in the source data.

There are no functions, types, includes, or runtime logic in the visible chunk. The dependency is purely preprocessor-level: other AMD DRM driver code can include this header alongside address-definition headers and use these masks/shifts when composing register reads/writes. Integration likely depends on exact naming alignment with corresponding register address macros from adjacent ASIC register headers, but those files are not visible here.

Risks are typical for generated register headers: any incorrect mask or shift silently causes wrong MMIO bit manipulation. Reserved masks are explicitly defined and should not be treated as writable feature fields. Several fields are override enables paired with override values, so code must set both correctly and avoid leaving override enables asserted unintentionally. IRQ clear/status pairs and fast-calibration flags are bit-level controls where write-one-clear or status semantics would need confirmation from register documentation or calling code, not from this header alone.

Study notes: read field groups by register comment boundaries such as `//DPCSSYS_CR1_RAWLANE3_DIG_PCS_XF_RX_OVRD_IN`. Most registers are 16-bit, as masks top out at `0xFFFFL`. Repeated lane blocks are highly mechanical; compare lane number prefixes before assuming a field applies globally. This chunk begins mid-definition and ends truncated at `DPCSSYS_CR1_RAWAONLANE2_DIG_LANE_XCVR_MOD`, so file-level guards, includes, earlier lane definitions, and trailing lane/register definitions are not visible.
