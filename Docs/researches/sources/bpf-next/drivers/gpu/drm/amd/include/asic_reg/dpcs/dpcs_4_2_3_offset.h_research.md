# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`
Chunk count: 5

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h/chunk-de8071f64788-00001-of-00005_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h/chunk-de8071f64788-00002-of-00005_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h/chunk-de8071f64788-00003-of-00005_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h/chunk-de8071f64788-00004-of-00005_research.md` |
| 5 | 1048576-1303583 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h/chunk-de8071f64788-00005-of-00005_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-de8071f64788-00001-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`

This chunk is a generated-style AMD GPU register offset header for DPCS/DCIO display hardware in the `dpcs_4_2_3` register block. It contains only preprocessor constants: MMIO register offsets using `reg...` names, indirect CR-space indexes using `ix...` names, and matching `..._BASE_IDX` constants. The include guard is `_dpcs_4_2_3_OFFSET_HEADER`.

Important symbols are organized by commented `addressBlock` regions. Visible MMIO blocks include DPCSSYS CR address/data pairs for CR0-CR4, panel power sequencers `PWRSEQ0` and `PWRSEQ1`, RDPCS TX instances `RDPCSTX0` through `RDPCSTX4`, limited RDPCS pipe PHY control aliases, DCIO global registers, DC GPIO/DDC/HPD/AUX registers, and UNIPHY reserved macro-control ranges. Most MMIO offsets use base index `2`, which likely selects the relevant register aperture/table in AMD’s register access macros.

The `ixDPCSSYS_CR0_...` section defines indirect register indexes behind the CR address/data interface. It covers supervisor digital/analog PLL, spread-spectrum, power, RTUNE, lane-level TX/RX controls, raw common registers, raw lane PCS/FSM/IRQ/PMA/TX/RX controls, and per-lane repeated address layouts. The visible chunk reaches into `RAWLANE3` and is truncated mid-definition, so later CR0 entries and any CR1-CR4 indirect definitions are not visible here.

Dependencies are implicit rather than included: this header depends on AMD DRM display code including it alongside register field/mask headers and using AMD register access helpers that understand `reg*`, `ix*`, and `*_BASE_IDX` conventions. It has no functions, types, or runtime logic.

Integration role is hardware ABI mapping: these numeric constants bind driver code to exact ASIC register addresses. Consumers use them to program display PHYs, AUX/DDC GPIOs, HPD, panel power sequencing, UNIPHY routing, PLL updates, and low-level link bring-up/debug paths.

Risks are mostly maintenance and hardware-correctness risks. A wrong offset or base index can silently write the wrong hardware register. The visible “Hack to be cleaned up after bring up” aliases `RDPCSPIPE2/3/4` onto existing pipe 0/1 addresses, which is explicitly temporary and risky if later code assumes independent pipe registers. Repeated reserved UNIPHY ranges also overlap numerically with RDPCSTX ranges, so access path/context matters.

Study notes: treat this file as data, not logic. Read it by block comments first, then by naming pattern. `reg...` constants are direct register offsets; `ix...` constants are indirect indexes accessed through CR address/data registers. Repetition across instances encodes per-engine/per-lane layout regularity and is useful for spotting expected stride patterns, but edits should come from authoritative register generation sources rather than hand changes.

### Chunk 2: `chunk-de8071f64788-00002-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`

This chunk is a generated-style AMD GPU register offset header for DPCS 4.2.3 DisplayPort/PHY control blocks. It contains only preprocessor constants mapping symbolic register names to hexadecimal indirect-register offsets. There is no executable logic, types, functions, or bitfield definitions visible here.

Important symbols are the `ixDPCSSYS_*` macros. The visible range covers the tail of `CR0` plus the beginning and large portions of `CR1`, including:
- `CR0_RAWAONLANE[0-3]` and `CR0_RAWAONLANEX` offsets around `0x4000-0x7051`, covering RX adaptation, DFE, slicer control, MPLL, signal detect, calibration, firmware config, and TX DCC controls.
- `CR0_SUPX` offsets around `0x8000-0x8096`, covering supervisor/common PLL, bandgap, prescaler, rtune, power/timer, and analog status registers.
- `CR0_LANEX` offsets around `0x9000-0x90ff`, covering generic lane TX/RX override, power, VCO calibration, CDR, RX adaptation, RX statistics, analog TX/RX, and PHY measurement controls.
- `CR0_RAWLANEX` offsets around `0xe000-0xe0c8`, covering lane PCS/PMA transfer, FSM, IRQ, TX/RX control, and ATE override registers.
- `CR1` begins at `// addressBlock: dpcssys_cr1_rdpcstxcrind` with base address `0x0`, then repeats the same style of `SUP`, `LANE[0-3]`, `RAWCMN`, `RAWLANE[0-3]`, and `RAWAONLANE*` offsets.

The naming scheme encodes register hierarchy: `DPCSSYS` system, `CR0`/`CR1` instance, block such as `SUP`, `LANE`, `RAWLANE`, `RAWAONLANE`, or `RAWCMN`, then sub-blocks like `DIG`, `ANA`, `PCS_XF`, `PMA_XF`, `FSM`, `IRQ_CTL`, `TX_PWRCTL`, `RX_ADPTCTL`, and final register purpose. Lane-specific groups are laid out predictably with `0x100` spacing, for example `CR1_RAWLANE0` at `0x3000`, lane 1 at `0x3100`, lane 2 at `0x3200`, and lane 3 at `0x3300`.

Dependencies are implicit C preprocessor inclusion by AMD DRM driver code. These macros likely pair with separate mask/shift headers or register access helpers elsewhere, but this chunk itself provides only offsets. It depends on consumers knowing the correct indirect register aperture/address block and whether a symbolic offset belongs to `CR0`, `CR1`, lane-specific, broadcast-like `LANEX`, or `RAW*` register space.

Integration role: this header is ABI/binary-tooling relevant because the literal offsets are hardware contract data. Driver code, debug tooling, firmware bring-up code, or register dump tooling can use these symbols to read/write DPCS PHY/display registers without hard-coded numeric offsets.

Risks:
- The file is easy to misuse because similarly named `CR0` and `CR1` macros often share identical numeric offsets but target different address blocks.
- `LANEX`/`RAWLANEX` and concrete `LANE0-3` symbols are not interchangeable unless the hardware access path explicitly supports that aliasing.
- Offset gaps are present, so consumers should not assume every numeric address in a range is valid.
- This chunk is partial and ends mid-token at `ixDPCSSYS_CR1_RAWAONLANE2_DIG_R`, so completeness cannot be assessed from the prompt.

Study notes: read these constants as a hardware register map, not normal application code. The most useful patterns are block base offsets and repeated lane deltas. For manual tracing, identify the instance (`CR0` vs `CR1`), then the lane/common block, then whether the register is digital control/status, analog control/status, calibration, FSM, IRQ, or override-related.

### Chunk 3: `chunk-de8071f64788-00003-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`

This chunk is a hardware register offset header for AMD DRM DPCS 4.2.3 blocks. It contains only C preprocessor `#define` constants mapping symbolic register names to hexadecimal offsets; there are no functions, types, includes, build rules, tests, or runtime logic visible here.

Important visible structure:

- `ixDPCSSYS_CR1_*` definitions continue from an earlier chunk, covering `RAWAONLANE2`, `RAWAONLANE3`, generic `RAWAONLANEX`, `SUPX`, `LANEX`, and `RAWLANEX` register regions.
- A new visible address block begins:
  `// addressBlock: dpcssys_cr2_rdpcstxcrind`
  with base address `0x0`.
- `ixDPCSSYS_CR2_*` definitions then mirror much of the CR1 layout for `SUP`, `LANE0` through `LANE3`, `RAWCMN`, `RAWLANE0` through `RAWLANE3`, `RAWAONLANE0` through `RAWAONLANE3`, generic `RAWAONLANEX`, and the beginning of `SUPX`.
- Repeated lane groups use predictable offset bands:
  `LANE0` around `0x1000`, `LANE1` around `0x1100`, `LANE2` around `0x1200`, `LANE3` around `0x1300`; raw lanes around `0x3000`-`0x33c8`; AON lanes around `0x4000`-`0x4351`; generic `X` aliases around `0x7000`.
- Register families include PLL/clock controls, TX/RX power controls, DCC calibration, RX adaptation, DFE taps, slicer controls, VCO/CDR, IRQ controls, PMA/PCS crossbar controls, analog override/status registers, and firmware/config/status fields.

Dependencies are implicit: consumers must include this header and use these macros with the AMDGPU/DPCS register access layer. The file supplies offsets only; bit masks, field shifts, access semantics, locking, sequencing, and MMIO/indirect access helpers are not present in this chunk.

Integration role: this is low-level ASIC ABI data. Driver code can refer to stable symbolic names instead of numeric offsets when programming or reading DPCS PHY/display registers. The `CR1` and `CR2` prefixes distinguish two register/address-block namespaces, while lane-specific and `LANEX`/`RAWAONLANEX` forms support both concrete-lane and generic-lane addressing patterns.

Risks and caveats:

- The chunk starts mid-token (`X_DCC_CAL_IDF_CODE_0 ... 0x423e`) and ends mid-definition, so this partial view cannot establish full header syntactic validity.
- These constants are hardware-contract values; an incorrect offset can read or write the wrong PHY register.
- Apparent gaps, such as skipped offsets, should be treated as intentional reserved/unimplemented register holes.
- Similar repeated lane definitions make copy/paste or generator mistakes hard to spot by eye.
- Some visible lane groups differ in coverage: for example, CR2 `LANE0`/`LANE3` show fewer RX-side definitions than `LANE1`/`LANE2` in this chunk. Do not normalize these without checking the complete generated source or hardware spec.

Study notes: read this as a generated register map, not hand-authored logic. The useful mental model is hierarchical naming: `DPCSSYS` system, `CR1`/`CR2` block, region such as `SUP`, `LANE`, `RAWLANE`, `RAWAONLANE`, then functional register name. When tracing driver code, search for exact macro names or shared suffixes like `TX_PWRCTL_DCC_DAC_CTRL`, `RX_ADPTCTL_ADPT_CFG_0`, or `IRQ_CTL_IRQ_MASK` to find the code paths that program these offsets.

### Chunk 4: `chunk-de8071f64788-00004-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`

This chunk is a generated-style AMDGPU ASIC register offset header for DPCS 4.2.3. It contains only preprocessor constants mapping symbolic register names to hexadecimal indirect register offsets. The visible range covers the tail of `DPCSSYS_CR2` and much of `DPCSSYS_CR3`.

Important symbols are all `#define ixDPCSSYS_*` constants. The names encode register blocks and sub-blocks: `SUP`/`SUPX` supervisor/common PHY registers, `LANE0` through `LANE3` per-lane registers, `LANEX` lane-broadcast aliases, `RAWCMN`, `RAWLANE*`, and `RAWAONLANE*` raw/common/always-on lane spaces. Functional groups include MPLL/SSC clocking, bandgap and RTUNE analog controls, TX/RX power states, VCO/CDR calibration, RX adaptation/DFE/CTLE/VGA status, PCS/PMA transfer registers, IRQ controls, firmware config, DCC calibration, and analog override/status registers.

The visible configuration is entirely address data. `DPCSSYS_CR3` begins at an `addressBlock: dpcssys_cr3_rdpcstxcrind` comment with base address `0x0`; offsets then use repeated ranges: supervisor at `0x0000`, lane blocks around `0x1000`-`0x13ff`, raw common at `0x2000`, raw lanes at `0x3000`-`0x33c8`, raw always-on lanes at `0x4000`-`0x4351`, supervisor broadcast at `0x8000`, and lane broadcast at `0x9000`. `DPCSSYS_CR2` uses similar broadcast ranges near `0x8000`, `0x9000`, and `0xe000`.

There are no includes, types, functions, or direct dependencies visible in this chunk. Integration is by textual inclusion into AMD DRM display/PHY code that needs stable symbolic names for MMIO or indirect-register access macros. The `ix` prefix suggests these constants are indirect-register indices rather than full CPU-visible MMIO addresses.

Risks are mostly hardware-contract risks: any wrong offset silently targets the wrong PHY/control register. Because many blocks are repeated with small lane-based deltas, copy-generation errors could be hard to spot. Some lane blocks are sparse; for example visible `LANE0` and `LANE3` omit many RX definitions that `LANE1`/`LANE2` include, which may be intentional but should not be normalized without checking the source register spec. This chunk starts and ends mid-file, so include guards, provenance comments, and the rest of `ixDPCSSYS_CR3_LANEX_*` are not visible.

Study notes: read names as a hierarchy: `DPCSSYS_CR3_LANE2_DIG_RX_ADPTCTL_DFE_TAP3_STATUS` means DPCS system CR3, lane 2, digital RX adaptation-control DFE tap 3 status, offset `0x1270`. Broadcast aliases such as `LANEX`, `RAWLANEX`, and `RAWAONLANEX` likely let driver code address all lanes or a selected lane through an indexed aperture. This file is ABI/binary-tooling relevant because these constants form the driver’s hardware register map.

### Chunk 5: `chunk-de8071f64788-00005-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`

This chunk is a generated-style AMD GPU register offset header for DPCS 4.2.3. It contains only preprocessor constants mapping symbolic register names to hexadecimal register indices/offsets, with no functions, structs, or executable logic. The visible section ends the header with `#endif`.

Important symbol families are grouped by DPCS instance and block:

- `ixDPCSSYS_CR3_*`: tail of CR3 lane/raw-lane definitions.
- `ixDPCSSYS_CR4_*`: full visible CR4 address block, introduced by comments:
  - `addressBlock: dpcssys_cr4_rdpcstxcrind`
  - `base address: 0x0`
- `SUP`, `SUPX`: common/supervisor PLL, reference clock, spread-spectrum, bandgap, RTUNE, analog status/control registers.
- `LANE0` through `LANE3`, plus `LANEX`: per-lane digital/analog TX/RX, power, calibration, CDR, DFE, slicer, statistics, MPHY, and override registers.
- `RAWCMN`, `RAWLANE0` through `RAWLANE3`, `RAWLANEX`: raw common/lane PCS/PMA/FSM/IRQ/TX/RX control register views.
- `RAWAONLANE0` through `RAWAONLANE3`, plus `RAWAONLANEX`: always-on lane adaptation/calibration/status registers.

Dependencies are purely textual C preprocessor use: consumers include this header to use stable names instead of hard-coded numeric offsets. The file depends on surrounding include guards and naming conventions not fully visible in this chunk. No other headers are included in the visible section.

Integration role is hardware ABI-facing: these constants are likely consumed by AMD DRM/display code that performs indirect register access for DPCS PHY/link training, PLL setup, lane power sequencing, RX adaptation, IRQ handling, diagnostics, or low-level bring-up. The numeric layout is patterned: lane-specific ranges commonly step by `0x100`, for example CR4 `LANE1` starts around `0x1100`, `LANE2` around `0x1200`, `LANE3` around `0x1300`; raw lanes use `0x3000`, `0x3100`, etc.; always-on lanes use `0x4000`, `0x4100`, etc. Aggregate `LANEX`/`RAWLANEX`/`RAWAONLANEX` aliases live at high ranges such as `0x9000`, `0xe000`, and `0x7000`.

Risks are mainly correctness and synchronization risks. Any wrong offset silently targets the wrong hardware register. Because many definitions are repetitive and differ only by lane number or suffix, copy/paste or generator errors are hard to detect by review. Some visible sequences have intentional gaps, such as missing CR4 supervisor offsets around `0x0023`, `0x0060`, `0x006a`, `0x006c`, `0x0076`, `0x007d-0x0080`, and lane gaps like `LANE0` lacking much of the RX block visible for `LANE1/2`; consumers must not assume dense contiguous layouts unless separately verified.

Study notes: read this as a register map, not business logic. Track prefixes first (`CR4_SUP`, `CR4_LANE1`, `CR4_RAWLANE2`) and then the functional block (`DIG_RX_ADPTCTL`, `DIG_IRQ_CTL`, `ANA_RX`, etc.). For code using these constants, the key question is whether it chooses the correct instance/lane alias and whether the paired mask/shift/header definitions, not visible here, match the same register generation.
