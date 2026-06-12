# Chunk Research: chunk_6bcee5f37ef8_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`
Line range: 4859-7245

## Scope

This chunk is part of a generated AMD DPCS 4.2.2 register offset header. It contains preprocessor offset constants only: no C functions, structs, enums, storage, executable branches, or inline helpers.

The visible API surface is 2,383 `#define` macros named with the `ixDPCSSYS_...` convention. Each macro maps one DPCS indirect register symbolic name to a hexadecimal register index within a DPCS address block. The range starts mid-table at `ixDPCSSYS_CR1_RAWAONLANE3_DIG_AFE_CTLE_IDAC_OFST` and ends mid-table at `ixDPCSSYS_CR2_SUPX_ANA_MPLLA_CTR2`.

## API Surface

The chunk exports register-address macros for two DPCS controller regions:

- CR1 residual groups from the earlier `dpcssys_cr1_rdpcstxcrind` address block: `CR1_RAWAONLANE3`, `CR1_RAWAONLANEX`, `CR1_SUPX`, `CR1_LANEX`, `CR1_RAWMEM`, and `CR1_RAWLANEX`.
- CR2 groups beginning at the visible `// addressBlock: dpcssys_cr2_rdpcstxcrind` comment: `CR2_SUP`, `CR2_LANE0` through `CR2_LANE3`, `CR2_RAWCMN`, `CR2_RAWLANE0` through `CR2_RAWLANE3`, `CR2_RAWAONLANE0` through `CR2_RAWAONLANE3`, `CR2_RAWAONLANEX`, and the beginning of `CR2_SUPX`.

Representative offset ranges visible in this chunk:

- `CR1_RAWAONLANE3`: lines 4859-4939, offsets `0x4301`-`0x4351`.
- `CR1_RAWAONLANEX`: lines 4940-5021, offsets `0x7000`-`0x7051`.
- `CR1_SUPX`: lines 5022-5160, offsets `0x8000`-`0x8096`.
- `CR1_LANEX`: lines 5161-5363, offsets `0x9000`-`0x90ff`.
- `CR1_RAWMEM`: lines 5364-5365, offsets `0xa000` and `0xc000`.
- `CR1_RAWLANEX`: lines 5366-5490, offsets `0xe000`-`0xe0c8`.
- `CR2_SUP`: lines 5495-5633, offsets `0x0000`-`0x0096`.
- `CR2_LANE0`/`LANE3`: compact per-lane tables, each 85 macros ending at `ANA_TX_RESERVED4`.
- `CR2_LANE1`/`LANE2`: full per-lane tables, each 203 macros ending at `ANA_RX_RESERVED1`.
- `CR2_RAWCMN`: lines 6210-6261, offsets `0x2000`-`0x2040`.
- `CR2_RAWLANE*`: four 125-macro raw lane tables, offsets `0x3000`-`0x33c8`.
- `CR2_RAWAONLANE*` and `CR2_RAWAONLANEX`: five 82-macro always-on raw lane tables, offsets `0x4000`-`0x7051`.
- `CR2_SUPX`: lines 7172-7245, offsets `0x8000`-`0x804d`, truncated before the rest of its supervisor analog table.

These are address constants only. Field shifts and masks for the same register names are expected in the paired `dpcs_4_2_2_sh_mask.h` header.

## Register Groups And State

The CR1 always-on lane section exposes analog-front-end and receiver adaptation offsets for raw lane 3 and the generic lane-X instance. The names cover AFE attenuation/CTLE IDAC offsets, RX adaptation IQ/FOM, DFE phase/data/error/bypass offsets, reference levels, phase-adjust tables, MPLLA/MPLLB coarse tuning, adaptation result registers, signal-detect controls, DCC calibration codes, TX DCC bank access, firmware calibration/adaptation configuration, transceiver-mode override/input registers, and TX DCC configuration.

The CR1 `SUPX` group mirrors the supervisor control/status space at the high `0x8000` range. It includes ID code, reference-clock overrides, MPLLA/MPLLB divider and HDMI clock overrides, PLL override words, spread-spectrum peak/step values, charge-pump overrides, supervisor and prescaler overrides, ASIC input observation registers, analog prescaler/RTUNE/bandgap controls, MPLLA/MPLLB analog control/ATB/reserved registers, MPLL power-control status/configuration, clock/reset timing, RTUNE status and counters, TX calibration code, and analog override output views.

The CR1 `LANEX` group defines a generic lane register table at offsets `0x9000`-`0x90ff`. It spans ASIC lane/TX/RX override registers, TX power-state and timing registers, TX DCC and clock-alignment controls, LBERT controls, RX statistic counters and masks, TX/RX analog override inputs/outputs, TX driver controls, TX power-state analog tables, TX impedance/VREG/PLL tuning, RX CDR/PLL/PI/DFE/VGA/CTLE/slicer/DTB/eye-scan/term/calibration controls, RX equalization adaptation control, and RX ATB/reserved entries.

The CR1 raw-memory and raw-lane-X section exposes only two raw memory anchors, `DIG_ROM_CMN0_B0_R0` and `DIG_RAM_CMN0_B0_R0`, followed by raw PCS/XF lane offsets. The raw lane table covers PCS TX/RX override/input/output paths, raw TX control and LBERT-style controls, RX/TX status, PCS/XF interface registers, rate-change and pipe-control registers, PCS status and event flags, training/bypass state, message/request/ack registers, debug bus controls, firmware and standby controls, and a second TX override word.

The CR2 address block begins at line 5493. Its `SUP` group repeats the same supervisor pattern at low offsets `0x0000`-`0x0096`, while `SUPX` begins again at high offsets `0x8000` and is only partly visible in this chunk. The CR2 supervisor state covers PLL/reference-clock control, ASIC input observation, analog controls, MPLL power and lock state, RTUNE state, timing counters, and analog override outputs.

The CR2 lane groups expose per-lane digital and analog state. `LANE0` and `LANE3` are shorter slices that stop at TX analog reserved registers, while `LANE1` and `LANE2` include the full RX analog region through `ANA_RX_RESERVED1`. This asymmetry is visible in the generated offsets and may reflect hardware lane capability/layout rather than source editing.

The CR2 raw common, raw lane, and raw always-on lane groups are generated tables for lower-level PCS/common and analog-front-end paths. They repeat the same register motifs for each lane number, with base offsets changing by lane (`0x3000`, `0x3100`, `0x3200`, `0x3300` for raw lanes and `0x4000`, `0x4100`, `0x4200`, `0x4300` for raw always-on lanes). `RAWAONLANEX` provides the generic high-offset lane-X form at `0x7000`-`0x7051`.

## Control Flow

There is no runtime control flow in this chunk. The only sequencing is generator order:

1. Continue the CR1 register offset tables already opened before this chunk.
2. Emit complete CR1 lane-X/raw-memory/raw-lane-X ranges.
3. Start the visible CR2 `dpcssys_cr2_rdpcstxcrind` address block.
4. Emit CR2 supervisor, lane, raw common, raw lane, raw always-on lane, and partial supervisor-X ranges.

Runtime behavior is entirely external. Driver code will use these offset macros with DPCS register access helpers and with shift/mask macros from the paired mask header when performing reads, writes, and read-modify-write operations.

## Dependencies

- The chunk depends on the enclosing header prologue, include guard, and generated-file metadata outside this line range.
- Field-level interpretation depends on `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`; this offset header alone does not expose bit positions, masks, access widths, reset values, or valid enumerations.
- Consumers must include the ASIC-matched 4.2.2 headers. Similar names exist in `dpcs_4_2_0_offset.h`, `dpcs_4_2_3_offset.h`, and older DPCS headers, but cross-version compatibility cannot be assumed without checking the full generated tables.
- Hardware semantics come from AMD DPCS/DCIO register specifications. Names such as `MPLL_LOCK`, `FSM_STATE`, `RTUNE_DONE`, `PSTATE`, `RX_ADAPT_DONE`, and `TX_DCC_*` imply stateful hardware behavior, but this chunk does not define polling rules, side effects, or timing units.

## Risks

- Boundary risk: line 4859 starts after `ixDPCSSYS_CR1_RAWAONLANE3_DIG_AFE_ATT_IDAC_OFST` on line 4858. A chunk-only consumer sees lane 3 always-on offsets beginning at `0x4301`, not the true first offset `0x4300`.
- Boundary risk: line 7245 ends at `ixDPCSSYS_CR2_SUPX_ANA_MPLLA_CTR2`; `CR2_SUPX_ANA_MPLLA_CTR3` and the rest of the CR2 SUPX analog/supervisor table continue after this chunk.
- Duplicate numeric offsets are intentional across different CR instances and lane-generic groups. For example CR1 and CR2 raw always-on lane 3 both use offsets in the `0x4300` range under different macro prefixes. Code that strips the CR/lane prefix could create collisions.
- Generated-header drift risk: these offsets must remain synchronized with the paired shift/mask header and the ASIC register spec. Incorrect offsets compile cleanly but can direct register writes to the wrong hardware state.
- Lane-layout risk: CR2 `LANE0` and `LANE3` contain fewer visible offsets than `LANE1` and `LANE2`. Downstream code should not assume every lane table has the same terminal register or count.
- Reserved-register risk: many `*_RESERVED*` offsets are exposed. Their presence preserves layout but does not mean software may safely write arbitrary values to them.
- Semantic risk: this file names register addresses but not access permissions. Status-like registers, override inputs, firmware controls, calibration controls, and self-clearing or timing-sensitive registers require external driver/spec context.

## Unresolved Cross-Chunk References

- Previous chunk: the CR1 address block and the beginning of `CR1_RAWAONLANE3` are outside this slice. In particular, `ixDPCSSYS_CR1_RAWAONLANE3_DIG_AFE_ATT_IDAC_OFST` at offset `0x4300` is immediately before the requested range.
- Next chunk: `CR2_SUPX` continues with `ixDPCSSYS_CR2_SUPX_ANA_MPLLA_CTR3`, additional MPLLA/MPLLB analog controls, MPLL power-control/status registers, RTUNE/clock-reset registers, and later file content.
- Whole-file context: include guard, copyright/generation comments, earlier DCIO/CR0/CR1 offsets, and final epilogue are outside this chunk.
- Integration context: no call sites are visible here, so the report cannot determine which macros are used by AMD DRM display code, which are read-only versus writable, or which require ordered programming sequences.
