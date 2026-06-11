## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`

This chunk is a register bitfield mask/shift header for AMD NBIO 6.1 GPU hardware, specifically a Synopsys/DWC `E12MP_PHY_X4_NS_X4_0` PHY block. It contains only preprocessor `#define`s: no functions, types, includes, or executable logic are visible. The chunk starts mid-definition and ends mid-definition, so it is a partial view.

Important symbols follow a consistent generated naming scheme:

- `...__FIELD__SHIFT` gives the bit offset.
- `...__FIELD_MASK` gives the field mask, usually 16-bit values with `L` suffix.
- Register groups are introduced by comments such as `//DWC_E12MP_PHY_X4_NS_X4_0_LANE1_DIG_RX_ADPTCTL_ADPT_CFG_0`.

The visible register coverage is mostly PHY lane control/status:

- Lane 0 tail: RX adaptation status/config, RX stat counters/match controls, analog TX/RX override outputs, analog calibration/status, and analog measurement/control fields.
- Lane 1 large section: ASIC lane/TX/RX override inputs and outputs, ASIC-visible TX/RX state, TX/RX power-state controls, power-up timing, LBERT test controls, RX VCO calibration, RX CDR/DPLL controls, RX adaptation config/status, RX stat counters, and analog TX/RX override/calibration/status fields.

Integration role: other AMDGPU/NBIO code can include this header and use these macros when composing or decoding MMIO/register values. The file likely pairs with address/offset headers, while this header supplies only bit layout metadata.

Dependencies are implicit C preprocessor use only. The macros depend on consumers applying masks/shifts correctly to integer register values. No visible dependency on Linux APIs appears in this chunk.

Risks and cautions:

- This is hardware ABI-like data: incorrect masks or shifts can directly misprogram PHY power, reset, CDR/VCO, adaptation, loopback, or calibration behavior.
- Many fields are lane-repeated with nearly identical names for lane 0 and lane 1; copy/paste or lane mismatch errors would be easy.
- Reserved fields are explicitly defined; writers should avoid setting them unless hardware documentation requires it.
- Some names appear odd or generated, e.g. `ASM1_DON`, `FREG_TUNE_START_VAL`, `LOS_LPFS_EN`, and `shor_en_reg`; do not “fix” spelling without confirming the source register spec.

Study notes: treat this as generated register metadata, not hand-authored logic. The useful way to read it is by register block: ASIC override paths, power-state sequencing, VCO/CDR calibration, adaptation/equalization, statistics, then analog control/status.
