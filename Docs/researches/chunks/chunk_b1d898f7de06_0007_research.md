# Chunk Research: chunk_b1d898f7de06_0007

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h`
Line range: 17086-19901

## Scope

This chunk is a generated AMD NBIO 6.1 default-value header slice. It contains 2,807 `#define` macros ending in `_DEFAULT`, each binding a generated register or register-memory symbolic name to a reset/default hexadecimal value. There are no C functions, structs, enums, or executable statements in the range.

The chunk starts mid-table inside `smnDWC_E12MP_PHY_X4_NS_X4_2_RAWCMNX_DIG_MEM_CMN5_B0_*`: lines 17072-17085 define earlier `B0_R0` through `B0_R13`, while this slice begins at `B0_R14`. It ends mid-register group at `smnDWC_E12MP_PHY_X4_NS_X4_3_RAWLANE1_DIG_IRQ_CTL_RX_PSTATE_IRQ_DEFAULT`; the remaining `RAWLANE1` interrupt clear/mask, PMA, TX, and RX control defaults continue after line 19901.

The visible address-block comments divide the chunk into:

- Continuation of the `X4_2` DWC E12MP PHY register defaults from a previous block.
- `nbio_lcu_kpfifo_kpfifo2_kpfifo_dir` at lines 17679-17685.
- `nbio_lcu_kpnp_kpnp2_kpnp_dir` at lines 17688-17699.
- `nbio_pipe_pcs_dwc_e12mp_phy_x4_ns3_dwc_e12mp_phy_x4_ns_UP16_dwc_e12mp_phy_x4_ns_UP16_mem_map` beginning at line 17702.

## APIs and Data Surface

The public surface is preprocessor constants. The naming convention is:

- `smn..._DEFAULT` for SMN-addressed NBIO/PHY defaults.
- `smnDWC_E12MP_PHY_X4_NS_X4_2_*` for the tail of PHY instance `X4_2`.
- `smnDWC_E12MP_PHY_X4_NS_X4_3_*` for the start and large body of PHY instance `X4_3`.
- `smnKPFIFO2_*` and `smnKPNP_SNPS2_*` for KPFIFO/KPNP LCU blocks between the two PHY instance sections.

Major macro groups visible in this slice:

- `X4_2_RAWCMNX_DIG_MEM_CMN5` and `X4_2_RAWCMNX_DIG_MEM_CMN6`: bank/register-array defaults using `B<n>_R<n>` names. This chunk includes the tail of CMN5 and a complete CMN6 run, followed by common control/default overrides for MPLLA/MPLLB and RAW lane aggregate controls.
- `X4_2_RAWLANEX_DIG_*`: aggregate lane defaults for PCS transfer (`PCS_XF`), FSM fast-path/calibration status, always-on (`AON`) adaptation and DFE offset defaults, IRQ controls, PMA transfer overrides, and TX/RX control defaults.
- `KPFIFO2`: primary TX FIFO HSCID and per-lane control defaults plus `PCS_PMA_SOFT_RESET`.
- `KPNP_SNPS2`: KPNP hardware/version/PHY/lane request/status, PMA control, PHY/lane reset, and register reset control defaults.
- `X4_3_SUP_*`: supervisor digital/analog defaults, including ID code, reference clock and MPLL override inputs, ASIC inputs, analog status, MPLLA/MPLLB power-control timing, spread-spectrum clocking parameters, RTUNE config/status/set values, and analog measurement/control defaults.
- `X4_3_LANE0` through `X4_3_LANE3`: per-lane defaults for ASIC TX/RX override and ASIC-in/out paths, TX/RX power states and timing, LBERT controls, RX VCO/CDR/adaptation controls, DFE/slicer offsets, RX statistics, analog TX/RX override outputs, and analog measurement/control registers.
- `X4_3_RAWCMN_DIG_MEM_CMN2` through `CMN6`: dense common-memory bank/register default arrays, mostly `B0..B7` and `R0..R31` patterns depending on the CMN block.
- `X4_3_RAWCMN_DIG_*` and `X4_3_RAWLANE0/1_DIG_*`: common and raw-lane digital defaults for MPLLA/MPLLB bandwidth/SSC overrides, PCS TX/RX transfer overrides, FSM fast calibration/status, AON adaptation offsets, IRQ status/control, PMA transfer overrides, and TX/RX control defaults.

The values are plain integer literals. In this range, `0x00000000` dominates, but there are many nonzero defaults such as ID values, override defaults, DFE offset defaults (`0x00000080`), enabled/reset defaults (`0x00000001`), lane/PMA defaults, and generated memory-table values.

## Control Flow

There is no executable control flow. Including this header only makes macro constants available to the preprocessor.

Runtime flow is introduced by consumers that include this header with companion NBIO register headers. `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c` includes:

- `nbio/nbio_6_1_default.h`
- `nbio/nbio_6_1_offset.h`
- `nbio/nbio_6_1_sh_mask.h`
- `nbio/nbio_6_1_smn.h`

`sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h` also includes the default, offset, and shift/mask NBIO headers. Actual read/modify/write behavior is therefore outside this chunk and depends on caller code choosing an address macro from the companion headers and optionally comparing against or programming these default constants.

## State and Hardware Meaning

This chunk describes hardware-visible reset/default state, not software-owned mutable state.

The `DWC_E12MP_PHY_X4_NS` names identify Synopsys/DesignWare E12MP x4 PHY-related NBIO blocks. The `X4_2` part appears to be a previous PHY instance continuing into this chunk; the `X4_3` part begins at a new address block and covers supervisor, lane, raw common, and raw lane register regions.

Important state clusters visible here include:

- Common PHY memory tables: `RAWCMNX_DIG_MEM_CMN5/CMN6` for `X4_2` and `RAWCMN_DIG_MEM_CMN2..CMN6` for `X4_3` encode generated bank/register defaults. Their `B<n>_R<n>` naming suggests microcoded or table-like hardware memory/register banks rather than individually documented C fields in this header.
- PLL and clocking state: `MPLLA`/`MPLLB` override, bandwidth, power-control timing, coarse-tune, skip-calibration, and SSC defaults control PHY clock source and spread-spectrum behavior.
- Lane power and calibration state: per-lane `TX_PWRCTL`, `RX_PWRCTL`, `RX_VCOCAL`, `RX_CDR`, and `RX_ADPTCTL` defaults cover lane power states, bring-up timing, VCO/CDR calibration, RX adaptation configuration, DFE taps, slicer levels, and status/statistics registers.
- PCS/PMA transfer state: `PCS_XF_*` and `PMA_XF_*` defaults define how PCS/PMA control and status signals are overridden or passed through on raw-lane paths.
- Always-on adaptation state: `DIG_AON_*` defaults include AFE/CTLE/VGA/DFE offset defaults, phase adjustment, RTUNE values, adaptation-done flags, and per-lane adaptation controls.
- Interrupt/reset state: `DIG_IRQ_CTL_*`, `KPFIFO2_PCS_PMA_SOFT_RESET`, `KPNP_SNPS2_KPNP_PHY_SOFT_RESET`, `KPNP_SNPS2_KPNP_LANE_SOFT_RESET`, and `KPNP_SNPS2_REG_RST_CTRL` expose reset and IRQ-related default values. This chunk only provides defaults; clear/ack side effects are not visible here.

## Dependencies

Direct compile-time dependencies are minimal because these are standalone macro definitions behind the file-level include guard. Practical use depends on:

- `nbio_6_1_smn.h` for SMN address constants matching the `smn...` names.
- `nbio_6_1_offset.h` and `nbio_6_1_sh_mask.h` for MMIO/register offset and bitfield shift/mask metadata used by NBIO callers.
- NBIO runtime code such as `nbio_v6_1.c` and PowerPlay/Vega10 include aggregation via `vega10_inc.h`.
- The generator or hardware register database that gives semantic meaning to dense names such as `RAWCMN_DIG_MEM_CMN*_B*_R*`; this header itself has no comments for individual memory-table entries.

The macro names are globally visible after inclusion. There is no namespace isolation beyond the generated prefixes.

## Risks and Gotchas

- The chunk boundaries are not semantic boundaries. It starts in the middle of `X4_2_RAWCMNX_DIG_MEM_CMN5_B0` and ends in the middle of `X4_3_RAWLANE1_DIG_IRQ_CTL`, so adjacent chunks are required for complete per-block accounting.
- `RAWCMNX` and `RAWCMN` are both present. `X4_2` uses `RAWCMNX`/`RAWLANEX` aggregate-style names in this range, while `X4_3` uses `RAWCMN` and numbered `RAWLANE0/1` names. Scripts that normalize names too aggressively can collapse distinct generated blocks.
- Dense `B<n>_R<n>` memory-table names are easy to treat as regular scalar registers, but the regular numbering suggests ordered table contents where sequence and completeness may matter.
- Several default values look like control bits with side effects if written to hardware, such as reset, IRQ clear/status, PMA/PCS override, and calibration controls. The header does not indicate whether a default is safe to write after boot or only documents reset state.
- `0x00000000` is very common, but nonzero values are not rare. Assuming zero defaults for omitted or repeated register groups would silently lose important ID, PLL, adaptation, reset, and offset values.
- Lane groups are repetitive but not necessarily interchangeable. `LANE0..LANE3` and `RAWLANE0/1` have similar-looking fields; incorrect instance substitution could target a valid but wrong lane.
- The generated macro surface can hide semantic differences between status, override input, override output, ASIC input/output, and analog measurement registers because all are represented as identical preprocessor integer constants.

## Unresolved Cross-Chunk References

- Lines before 17086 contain the start of `smnDWC_E12MP_PHY_X4_NS_X4_2_RAWCMNX_DIG_MEM_CMN5_B0_R0` through `R13`; this chunk starts at `R14`.
- The address-block comment for the initial `X4_2` PHY section is outside this line range, so the exact generated block label for the continued `X4_2` material must be taken from a prior chunk.
- Lines after 19901 continue `smnDWC_E12MP_PHY_X4_NS_X4_3_RAWLANE1_DIG_IRQ_CTL_*` with adaptation IRQs, clear fields, IRQ mask, PMA transfer defaults, TX control, and RX control definitions.
- The companion address and bitfield headers are needed to map these default constants to actual register offsets and field masks. This chunk alone cannot show which defaults are used by active NBIO code paths.
- Hardware enum meanings for MPLL settings, PCS/PMA override encodings, lane power states, RX adaptation values, DFE/slicer offsets, and reset/IRQ semantics are not defined in this header.
