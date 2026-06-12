# Chunk Research: chunk_770e4e5b3cb1_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 4749-7280

## Scope

This chunk is a middle slice of the generated DPCS 4.2.3 shift/mask header used by AMD display code. It is data-only C preprocessor content: the range defines bit-position (`__SHIFT`) and bit-mask (`_MASK`) constants for hardware registers, with no functions, structs, enums, inline helpers, runtime statements, or mutable software data.

The slice begins in the middle of `addressBlock: dpcssys_dcio_dcio_uniphy1_dispdec`, at `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED9`, after `RESERVED0` through `RESERVED8` were defined in the previous chunk. It then covers full reserved UNIPHY mask ranges for `DCIO_UNIPHY2`, `DCIO_UNIPHY3`, and `DCIO_UNIPHY4`, and switches at line 5429 into `addressBlock: dpcssys_cr0_rdpcstxcrind`. The CR0 section defines supervisor-level PLL/reference-clock/analog/RTUNE fields and the beginning of CR0 lane 0 TX/RX/status fields. The requested range ends mid-register at `DPCSSYS_CR0_LANE0_DIG_ANA_TX_TERM_CODE_OVRD_OUT__TX_TERM_CODE_MASK`; the remaining fields for that register continue after line 7280.

Within lines 4749-7280 there are 2,098 `#define` directives: 1,128 shift constants, 970 mask constants, and no non-shift/non-mask macro definitions. These macros describe 422 visible register symbols.

## APIs And Data Defined

- The exported API surface is generated preprocessor symbols of the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Consumers combine these with the matching DPCS 4.2.3 offset header symbols to build register field descriptors.
- `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED9` through `RESERVED57` define one field, `UNIPHY_MACRO_CNTL_RESERVED`, with shift `0x0` and full 32-bit mask `0xFFFFFFFFL`. The first nine reserved registers for UNIPHY1 are outside this range.
- `DCIO_UNIPHY2_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED57`, `DCIO_UNIPHY3_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED57`, and `DCIO_UNIPHY4_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED57` repeat the same full-width reserved field shape. These are opaque generated placeholders for per-UNIPHY macro control reserved registers.
- `DPCSSYS_CR0_SUP_DIG_IDCODE_LO` and `DPCSSYS_CR0_SUP_DIG_IDCODE_HI` expose a single `DATA` shift at bit 0 in this chunk. No masks are visible for those IDCODE registers in the requested range.
- CR0 supervisor digital override input fields cover reference clock, bandgap enable, HDMI mode enable, pre-HP override, MPLLA/MPLLB divided-clock and HDMI-clock override controls, MPLL multiplier/fractional-divider/state overrides, SSC peak and step-size fields, charge-pump overrides, prescaler override, supervisor control override, level override, debug, and ASIC input mirror fields.
- CR0 supervisor analog fields cover prescaler control, RTUNE control, bandgap control/status, switch power measurement, MPLLA/MPLLB miscellaneous registers, PLL override/ATB/control/reserved registers, MPLL power control override/status/timer/calibration/DAC fields, SSC generator spread type, clock/reset power-up timing, RTUNE debug/config/status/set/stat counters, and analog override outputs for MPLLA, MPLLB, RTUNE, bandgap, and PMIX.
- CR0 lane 0 digital ASIC fields cover lane loopback, lane enable, AC/JTAG RX enable, TX request/P-state/rate/width/MPLLB selection/data enable overrides, TX amplitude cursor controls, pre/post cursor controls, HDMI mode, clock-ready/detect-RX/invert/LPD/DC-coupling/extended-FIFO/MPHY/reset overrides, TX/RX acknowledgement/status override outputs, and ASIC input/output mirrors.
- CR0 lane 0 TX power/control fields cover TX P-state register layouts (`P0`, `P0S`, `P1`, `P2`), clock/data/reset/serial/refgen/VCM/word-clock/MPLL enable settings, PLL selection, data rate, RX-detect request, div4, termination source, power-down, termination and driver controls, TX power-up timing registers, DCC bank address/data, DCC DAC control/range/selection/ack/address, TX clock alignment control, and LBERT control.
- CR0 lane 0 RX/statistical monitor fields cover RX statistic load value, data masks, match pattern controls for CR1A/CR1B, statistic/correlation source selection, statistic counter enables, sample count and statistic counters, valid/loss control, calibration comparison clock control, extra high pattern bits, statistic stop, and the start of analog TX override output fields.
- The last partially visible register, `DPCSSYS_CR0_LANE0_DIG_ANA_TX_TERM_CODE_OVRD_OUT`, defines shifts for `TX_TERM_CODE`, `TX_TERM_OVRD_EN`, `TX_DRV_SRC`, `TX_DRV_SRC_OVRD_EN`, and `RESERVED_15_14`, plus only the first mask (`TX_TERM_CODE_MASK`) before the chunk boundary.

## Control Flow

There is no executable control flow in this chunk. The only "flow" is compile-time macro expansion:

1. `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` includes `dpcs/dpcs_4_2_3_offset.h` and this `dpcs/dpcs_4_2_3_sh_mask.h` header.
2. Resource initialization builds static shift and mask tables through macros such as `DPCS_DCN31_MASK_SH_LIST(__SHIFT)` and `DPCS_DCN31_MASK_SH_LIST(_MASK)`.
3. Link encoder and HPO DP link encoder code uses those populated tables with register read/write/update helpers. The direct consumers visible in the display tree mostly target RDPCSTX field macros, while this chunk's CR0 indirect and UNIPHY reserved symbols are available to any code that names them directly or through generated field-list macros.
4. The `DPCSSYS_CR0_*` names correspond to the `dpcssys_cr0_rdpcstxcrind` indirect control-register space. Their offsets live in `dpcs_4_2_3_offset.h` as `ixDPCSSYS_CR0_*` symbols, so runtime access must go through the RDPCS/DPCS CR address/data indirect path rather than treating these masks as direct MMIO registers.

Because the header only defines bit layouts, it does not branch, loop, allocate, lock, sleep, or perform IO by itself.

## State And Data Effects

- The chunk has no direct software state effects. It does not read or write memory or hardware.
- Its constants become compile-time metadata for manipulating display PHY and DCIO register fields. A shift/mask pair defines which bits later register helpers may preserve, clear, set, or extract.
- UNIPHY reserved macros describe full 32-bit reserved control words for UNIPHY1 tail registers and complete UNIPHY2-4 ranges. If used, they expose whole-register access to opaque macro-control locations rather than named semantic fields.
- CR0 supervisor fields represent hardware state around reference-clock selection, bandgap control, HDMI mode gating, supervisor overrides, PLL A/B configuration, SSC parameters, power/calibration/timer status, analog control/status, and RTUNE calibration/status.
- CR0 lane 0 fields represent hardware state for per-lane TX/RX override handshakes, link rate/width/P-state selection, TX amplitude/cursor tuning, termination/driver controls, TX power-up timing, DCC calibration, loopback/test behavior, clock alignment, LBERT, and RX statistic collection.
- Several registers use paired value and override-enable fields, for example `*_OVRD_EN`, `*_OVRD_OUT`, `*_ASIC_IN`, and `*_ASIC_OUT`. The state model implied by the fields is that software may force values while separately enabling the override path; wrong combinations can leave hardware using either the forced path or the ASIC-provided path unexpectedly.
- Many fields are 16-bit CR-register layouts, while UNIPHY reserved fields are 32-bit. Consumers must not assume a uniform register width across this chunk.

## Dependencies

- Matching offset/index definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`. For the CR0 symbols visible here, the offset header uses `ixDPCSSYS_CR0_*` indirect indexes; for the UNIPHY reserved symbols, it uses direct `regDCIO_UNIPHY*_UNIPHY_MACRO_CNTL_RESERVED*` offsets with `*_BASE_IDX` selectors.
- Direct platform include site: `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` includes `dpcs_4_2_3_offset.h` and `dpcs_4_2_3_sh_mask.h`.
- `dcn316_resource.c` builds `le_shift` and `le_mask` tables with `DPCS_DCN31_MASK_SH_LIST(__SHIFT)` and `DPCS_DCN31_MASK_SH_LIST(_MASK)`, defined in `sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn31/dcn31_dio_link_encoder.h`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/hpo/dcn31/dcn31_hpo_dp_link_encoder.h` defines `DCN3_1_HPO_DP_LINK_ENC_RDPCSTX_MASK_SH_LIST`, another DPCS-related mask/shift consumer path for HPO DP link encoder fields.
- This chunk depends structurally on the wider generated header. It does not open or close the include guard, and it begins and ends in the middle of larger generated register groups.
- The field names and bit layouts are generated hardware contracts. Their deeper semantic meaning depends on AMD's register database and the display PHY programming sequences elsewhere in the driver.

## Risks And Invariants

- Numeric fidelity is the main invariant. These generated shifts and masks can compile even if wrong, but later register writes would target incorrect bits in PHY, PLL, UNIPHY, or lane-control hardware.
- Every shift and mask pair must stay aligned by exact register and field spelling. Token-pasting consumers expect suffixes like `__SHIFT` and `_MASK` to match the field names exactly.
- The chunk is not self-contained. It starts after `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED0-8` and ends before the remaining masks for `DPCSSYS_CR0_LANE0_DIG_ANA_TX_TERM_CODE_OVRD_OUT`.
- Full-width `0xFFFFFFFFL` masks for reserved UNIPHY fields are intentional generated data, but they are risky to use casually because they represent opaque reserved registers with no bit-level semantics visible in this chunk.
- CR0 indirect masks must be paired with CR0 indirect indexes from the offset header. Treating `DPCSSYS_CR0_*` as direct MMIO names, or combining them with the wrong CR instance's index/address-data window, can program the wrong PHY control space.
- Instance and lane prefixes are semantically significant. `UNIPHY1` tail fields are not interchangeable with complete `UNIPHY2-4` ranges, and `CR0_LANE0` fields should not be assumed to cover other CR instances or lanes without checking later chunks.
- Several fields expose override-enable bits next to override values. Updating value bits without the enable bit, or leaving enable bits set across mode changes, can produce confusing hardware state even though the macro usage is syntactically correct.
- Reserved fields such as `RESERVED_15_10`, `RESERVED_15_14`, `RESERVED_15_4`, and `RESERVED` are named and masked here because the generator emitted them. Driver code should normally preserve reserved bits unless the hardware programming guide says otherwise.

## Unresolved Cross-Chunk References

- Earlier lines define `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED8`; this chunk only contains `RESERVED9` through `RESERVED57`.
- Lines after 7280 finish `DPCSSYS_CR0_LANE0_DIG_ANA_TX_TERM_CODE_OVRD_OUT` by defining the remaining masks, then continue with additional lane 0 analog TX/RX, PCS/PMA, IRQ, calibration, and subsequent CR/lane/register groups.
- Other CR0 lane numbers and CR1-CR4 equivalents are not visible in this chunk, so lane/instance symmetry cannot be proven from this slice alone.
- The actual indirect access mechanism for `dpcssys_cr0_rdpcstxcrind` is outside this header. The visible names imply use with RDPCS/DPCS CR address/data registers, but the helper functions and sequencing are in driver code outside the requested range.
- Legal field values, reset values, side effects, read/write permissions, and required ordering for PLL, RTUNE, DCC, RX statistics, and TX override programming are not encoded in the shift/mask macros.
- The final merged per-file report must reconcile this chunk with neighboring chunks to avoid double-counting partial UNIPHY1 and partial `ANA_TX_TERM_CODE_OVRD_OUT` coverage.
