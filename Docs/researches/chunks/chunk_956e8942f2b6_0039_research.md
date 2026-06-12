# Chunk Research: chunk_956e8942f2b6_0039

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 93642-96341

## Scope

This chunk is a middle slice of the generated NBIO 6.1 shift/mask header. It contains only C preprocessor `#define` constants and register comment anchors for the `DWC_E12MP_PHY_X4_NS_X4_2` PHY register family. There are no functions, structs, enums, inline helpers, executable statements, or local include directives in this range.

The range starts inside the tail of `DWC_E12MP_PHY_X4_NS_X4_2_LANE3_ANA_TX_ALT_BUS`: only the final mask macros for `osc_vptx`, `osc_vp_lvt`, `osc_vp`, `jtag_data_reg`, and `RESERVED_15_8` are visible. It then covers a contiguous set of lane 3 analog TX/RX field macros and a large repeated block of raw common digital memory data-register macros. The range ends on the comment anchor for `DWC_E12MP_PHY_X4_NS_X4_2_RAWCMN_DIG_MEM_CMN5_B0_R26`; that register's actual `DATA` shift and mask definitions are outside this chunk.

## APIs And Data Defined

- The exported API surface is generated macro data. Field macros follow the pattern `DWC_E12MP_PHY_X4_NS_X4_2_<REGISTER>__<FIELD>__SHIFT` and `DWC_E12MP_PHY_X4_NS_X4_2_<REGISTER>__<FIELD>_MASK`.
- This chunk contains 1,883 visible `#define` lines: 939 shift macros and 944 mask macros. The imbalance is from the range starting with mask-only `LANE3_ANA_TX_ALT_BUS` fields and ending with a comment-only next register.
- Lane 3 analog TX macros cover `ANA_TX_ATB1`, `ANA_TX_ATB2`, `ANA_TX_VBOOST`, `ANA_TX_TERM_CODE_DN`, `ANA_TX_TERM_CODE_UP`, `ANA_TX_IBOOST_CODE`, `ANA_TX_OVRD_CLK`, and `ANA_TX_MISC`. Field names describe analog test bus selection, VBOOST enable/override, TX termination code override/register values, IBOOST code, loopback/MPLL/word clock overrides, oscillator controls, and RX-detect reference override.
- Lane 3 analog RX macros cover `ANA_RX_ATB_IQSKEW`, `ANA_RX_DCC_OVRD`, `ANA_RX_PWR_CTRL1`, `ANA_RX_ATB_REGREF`, `ANA_RX_CDR_AFE`, `ANA_RX_PWR_CTRL2`, `ANA_RX_MISC_OVRD`, `ANA_RX_CAL_MUXA`, `ANA_RX_ATB_MEAS1`, `ANA_RX_ATB_MEAS2`, `ANA_RX_CAL_MUXB`, `ANA_RX_TERM`, `ANA_RX_SLC_CTRL`, and `ANA_RX_ATB_VREG`. Field names describe IQ phase adjustment, DCC/data-rate controls, RX power enables, ATB/regref measurement muxes, CDR/AFE phase detector controls, DFE/deserializer/loopback enable overrides, LOS/LFPS/short detection overrides, calibration muxes, RX termination, slicer controls, and VREG measurement/override points.
- Analog registers in this chunk are mostly 16-bit layouts. Many use low byte fields plus a `RESERVED_15_8` mask of `0xFF00L`; several multi-bit fields use packed masks such as `0x00FEL`, `0x00F0L`, `0x001FL`, `0x000CL`, `0x00E0L`, `0x007CL`, and `0x007EL`.
- Raw common digital memory macros begin at `RAWCMN_DIG_MEM_CMN2_B0_R0`. Each visible raw-memory register has exactly two macros: `__DATA__SHIFT` set to `0x0` and `__DATA_MASK` set to `0xFFFFL`.
- The raw-memory coverage is regular: complete `CMN2`, `CMN3`, and `CMN4` banks `B0` through `B7`, registers `R0` through `R31`, followed by `CMN5_B0_R0` through `CMN5_B0_R25`. The final `CMN5_B0_R26` anchor has no visible field macros in this chunk.

## Control Flow

There is no direct runtime control flow in this chunk. The macros influence runtime behavior only through code that includes this header and performs register reads, writes, or read-modify-write operations.

The typical consuming flow is:

1. A source file includes NBIO 6.1 offset/default/shift-mask headers.
2. Code selects a register address from the matching offset header, commonly through `smn...`, `mm...`, `SOC15_REG_OFFSET(...)`, `RREG32*`, or `WREG32*` access paths.
3. AMDGPU field helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, or related register access helpers paste register and field tokens into the `__SHIFT` and `_MASK` names defined here.
4. The resulting bit operations isolate, test, or update PCIe PHY lane 3 analog control/status fields or raw common memory data words.

Because this is generated macro data, compile-time success only proves that the token names exist. It does not validate that a shift/mask pair is correct for the hardware register being accessed.

## State And Data Effects

- The chunk has no mutable state and performs no I/O by itself.
- Its constants describe packed hardware state for NBIO 6.1's DesignWare `E12MP` x4 PHY instance `X4_2`, especially lane 3 analog TX/RX control and diagnostic registers plus common raw digital memory windows.
- Consumer-visible state affected through these macros includes analog test bus routing, TX VBOOST and termination values, TX/RX loopback clocks, MPLL and word-clock enables, RX data-rate/DCC settings, AFE/LOS/clock/DFE/deserializer enable overrides, calibration mux selection, RX termination enables, slicer controls, and ATB/VREG measurement points.
- The raw common memory `DATA` fields expose full 16-bit payload words. They likely represent indexed or table-like PHY common digital memory/register RAM; this chunk does not reveal the higher-level meaning of each bank/register location.
- Reserved and `NC*` fields are part of the published bit layout. Consumers should preserve them during read-modify-write unless hardware documentation or generated defaults explicitly allow writes.

## Dependencies

- Register address definitions are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_offset.h`; reset/default values are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h`.
- Visible include users in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`, `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_inc.h`.
- Consumers depend on exact macro spelling. The `DWC_E12MP_PHY_X4_NS_X4_2` prefix, the `LANE3` lane selector, bank/register suffixes such as `CMN4_B7_R31`, and field suffixes such as `__DATA__SHIFT` are all part of the compile-time API.
- The file-level include guard and any surrounding generated-header metadata are outside this line range.
- Hardware access semantics, including read-only/read-write status, write-one-to-clear behavior, required delays, and ordering rules, are not encoded in these shift/mask macros.

## Risks And Invariants

- Bit exactness is the core invariant. A wrong shift or mask can update the wrong analog PHY control bit while still compiling cleanly.
- Shift/mask pairs must remain aligned. Automated validation needs to account for chunk boundaries because this range begins with mask-only macros for `LANE3_ANA_TX_ALT_BUS` and ends before the shift/mask pair for `RAWCMN_DIG_MEM_CMN5_B0_R26`.
- Lane identity is significant. These macros are for `LANE3`; accidental substitution with neighboring lane 0/1/2 macro families would target the wrong PHY lane.
- Repeated raw-memory blocks are easy to corrupt mechanically. The `DATA` shift and mask values intentionally repeat, but the `CMN*`, `B*`, and `R*` names must advance exactly.
- Analog override fields are potentially sensitive. Fields named `ovrd_*`, `*_en_reg`, `loopback`, `term_code`, `vboost`, `dcc`, `dfe`, `deserial`, `los`, and calibration mux fields can affect link stability, diagnostics, or PHY bring-up if consumed incorrectly.
- Reserved and `NC*` masks indicate bit positions that should not be casually repurposed. Write paths should preserve unknown bits unless the hardware contract says otherwise.
- The raw common memory `DATA` fields use full-width `0xFFFFL` masks. Any consumer-side address selection mistake would not be constrained by narrower field masks.

## Unresolved Cross-Chunk References

- Lines before 93642 contain the comment anchor and shift macros for `DWC_E12MP_PHY_X4_NS_X4_2_LANE3_ANA_TX_ALT_BUS`, plus its earlier masks for `drv_source_reg`, `ovrd_alt_bus`, and `osc_vph`.
- Lines after 96341 contain the `RAWCMN_DIG_MEM_CMN5_B0_R26__DATA__SHIFT` and `__DATA_MASK` definitions, plus the rest of the `CMN5` raw common memory block and later register families.
- Absolute register addresses must be resolved through `nbio_6_1_offset.h`; reset values and intended default programming must be resolved through `nbio_6_1_default.h`.
- The C code that decides when to program these fields is outside this chunk, especially NBIO initialization, PCIe/PHY setup, virtualization paths in `mxgpu_ai`, and power-management include users.
- The semantic meaning of each raw common memory bank/register index is not visible here and likely requires generated register database context or hardware documentation.
