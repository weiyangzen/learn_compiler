# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h/chunk-5bd7555c526b-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h/chunk-5bd7555c526b-00002-of-00003_research.md` |
| 3 | 524288-782975 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h/chunk-5bd7555c526b-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-5bd7555c526b-00001-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h`

**Purpose:**  
This is a generated-style AMD GPU register offset header for DPCS 3.1.4 blocks. It maps symbolic register names to numeric indirect-register offsets for DPCS system, lane, raw lane, raw AON lane, and replicated “X” address spaces. The visible chunk is pure preprocessor data: no functions, structs, enums, or runtime logic.

**Important Symbols / Configuration:**  
The file is guarded by `_dpcs_3_1_4_OFFSET_HEADER` and uses `#define` constants such as `ixDPCSSYS_CR0_SUP_DIG_IDCODE_LO 0x0000`. Major visible groups include:

- `DPCSSYS_CR0_*`: first CR instance, including `SUP`, `LANE0`-`LANE3`, `RAWCMN`, `RAWLANE0`-`RAWLANE3`, `RAWAONLANE0`-`RAWAONLANE3`, and generic `LANEX`/`RAWLANEX`/`RAWAONLANEX` aliases.
- `DPCSSYS_CR1_*`: second CR instance begins after the CR0 table and repeats the same offset layout pattern; visible chunk ends partway through `CR1_LANE1`.
- Offset regions are highly regular: supervisor registers start near `0x0000`, physical lanes around `0x1000`-`0x13ff`, raw common at `0x2000`, raw lanes at `0x3000`-`0x33ff`, raw AON lanes at `0x4000`-`0x4351`, generic AON lane at `0x7000`, `SUPX` at `0x8000`, generic lane at `0x9000`, and generic raw lane at `0xe000`.

**Dependencies:**  
There are no include dependencies in the visible chunk. Consumers must include this header and combine these offsets with the AMDGPU register access machinery elsewhere. Bit fields, masks, shifts, base address handling, and actual read/write helpers are not present in this chunk.

**Integration Role:**  
This header provides ABI/binary-tooling-relevant numeric constants for hardware register addressing. Driver code can refer to stable symbolic names instead of hard-coded offsets when programming PLLs, TX/RX lane power states, adaptation controls, calibration/status registers, interrupt controls, DCC controls, and analog override/status paths.

**Risks:**  
The main risk is offset accuracy: a wrong constant can cause reads/writes to target the wrong hardware register. The repeated lane patterns reduce readability and make manual edits dangerous. Some lane groups differ visibly: for example `LANE0` and `LANE3` in CR0 expose fewer RX-related registers than `LANE1` and `LANE2` in this chunk, so assuming all lane blocks are identical would be unsafe. The chunk is incomplete, ending during the CR1 table, so full CR1 coverage cannot be verified here.

**Study Notes:**  
Treat this as generated register-map source, not handwritten logic. Useful review strategies are pattern checks across CR instances and lane numbers, verifying offset strides such as `LANE1` at `0x1100`, `LANE2` at `0x1200`, and raw lanes at `0x3100`, `0x3200`, etc. Pair this file with the corresponding mask/shift header, if present elsewhere, to understand register field semantics.

### Chunk 2: `chunk-5bd7555c526b-00002-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h`

This chunk is a generated-style AMD GPU register offset header for the DPCS 3.1.4 block. It consists entirely of `#define` constants mapping symbolic register names to hexadecimal indirect-register offsets. The visible range covers the tail of `DPCSSYS_CR1` lane/common/register groups and the beginning of `DPCSSYS_CR2`.

Important symbol patterns:

- `ixDPCSSYS_CR1_LANE{1,2,3}_...`: per-lane CR1 register offsets for ASIC override paths, TX/RX power control, RX adaptation, RX statistics, analog TX/RX controls, and test/measurement registers.
- `ixDPCSSYS_CR1_RAWCMN_...`: CR1 raw common block registers for MPLL state/control, SRAM init, firmware/PCS ID, always-on tuning values, and common power/reference controls.
- `ixDPCSSYS_CR1_RAWLANE{0..3}_...`: raw per-lane PCS/PMA/FSM/IRQ/TX/RX control offsets. The pattern repeats by lane with `0x100` spacing, e.g. `RAWLANE0` at `0x3000`, `RAWLANE1` at `0x3100`, etc.
- `ixDPCSSYS_CR1_RAWAONLANE{0..3}_...`: always-on lane calibration/adaptation/status registers, also repeated by lane with `0x100` spacing.
- `ixDPCSSYS_CR1_*LANEX*` and `RAW*LANEX*`: generic lane-X aliases at high offset windows such as `0x9000`, `0x7000`, and `0xe000`.
- `ixDPCSSYS_CR1_SUPX_...`: supervisor/common high-window aliases around `0x8000`.
- `ixDPCSSYS_CR2_...`: a new address block begins with the comment `// addressBlock: dpcssys_cr2_rdpcstxcrind`, base address `0x0`, then repeats the same supervisor and lane register layout for CR2.

Dependencies are preprocessor-level only: consumers include this header to use stable register names with AMDGPU register access helpers elsewhere. This file does not define bit fields, masks, functions, structs, or runtime logic; it only supplies numeric offsets.

Integration role: the constants are ABI/hardware-contract data for the AMD DRM driver. Correct values are critical because any register read/write using these names targets hardware directly through an indirect register aperture. The repeated lane and block naming lets higher-level driver code select CR instance, lane, and functional sub-block without hard-coding raw offsets.

Risks:

- Offset typos are high impact: a single wrong value can write the wrong PHY/PLL/adaptation/control register.
- The chunk shows partial-file boundaries: it starts mid-definition context and ends truncated at `#define ixDPCSSYS_CR2`, so include guards, generator comments, earlier CR1 offsets, and later CR2 entries are not visible here.
- Similar repeated names across `CR1`, `CR2`, `LANE`, `RAWLANE`, `RAWAONLANE`, `LANEX`, and `SUPX` make copy/paste mistakes easy to miss in review.
- Some lanes expose fewer visible RX/analog symbols than others in this chunk, but the surrounding file is unavailable, so absence should not be treated as a hardware fact from this view alone.

Study notes: read these names hierarchically: `ix` prefix, DPCS system instance (`CR1`/`CR2`), block (`SUP`, `LANE2`, `RAWLANE0`, `RAWAONLANE3`, etc.), then subsystem (`DIG_ASIC`, `DIG_RX_ADPTCTL`, `DIG_IRQ_CTL`, `ANA_TX`, `MPLL`, `RTUNE`). The numeric layout is structured: per-lane windows commonly advance by `0x100`, with functional clusters inside each window.

### Chunk 3: `chunk-5bd7555c526b-00003-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h`

This chunk is the tail of a generated-style AMDGPU DPCS/DCIO register-offset header for DPCS 3.1.4. It contains only C preprocessor constants: no functions, structs, includes, or executable logic are visible. The chunk begins mid-definition, so the first visible line is incomplete.

Important symbol groups:

- `ixDPCSSYS_CR2_*`: indirect DPCS CR2 register indices for lane 3, raw common, raw lanes, always-on raw lanes, supervisor/common PLL controls, lane-generic controls, and raw lane-generic aliases.
- `ixDPCSSYS_CR2_RAWLANE{0..3}_*`: repeated per-lane register windows, each offset by `0x100` from the previous lane, covering PCS/PMA crossbar, FSM status, IRQ controls, TX/RX control, and ATE override registers.
- `ixDPCSSYS_CR2_RAWAONLANE{0..3}_*`: repeated always-on lane diagnostics/adaptation/calibration register windows, also using regular `0x100` lane spacing.
- `ixDPCSSYS_CR2_RAWAONLANEX_*`, `ixDPCSSYS_CR2_LANEX_*`, and `ixDPCSSYS_CR2_RAWLANEX_*`: lane-generic alias windows, likely for code paths that address a selected lane through an indexed/generic lane aperture.
- `reg*` macros: direct display-decoder register offsets, generally paired with `*_BASE_IDX` set to `2`.

Visible address blocks include DCIO display decoder, GPIO/DDC/HPD/AUX controls, RDPCS TX blocks, DPCSSYS CR address/data windows, UNIPHY reserved macro-control ranges, RDPCS pipe controls, and panel power sequencing blocks.

Integration role: this header supplies symbolic register addresses for AMD display driver code that programs DPCS/DCIO hardware. The `regDPCSSYS_CR{0,1,2}_DPCSSYS_CR_ADDR/DATA` macros expose the indirect CR address/data ports, while the `ixDPCSSYS_CR2_*` constants name the values written through those ports. The `BASE_IDX` constants are part of AMDGPU’s register access convention for selecting the correct register base.

Notable risks and study points:

- Many direct `reg*` names intentionally alias the same numeric offsets across semantic blocks, e.g. RDPCS TX CR address/data and DPCSSYS CR address/data. Treat duplicate values as hardware aliases unless proven otherwise.
- UNIPHY reserved ranges overlap named RDPCS TX ranges in this chunk, so tooling that assumes unique register names per address could report false conflicts.
- No bit masks or field shifts are present here; correct use requires companion field-definition headers or hardware documentation.
- The file is likely generated from ASIC register metadata. Manual edits risk breaking silicon-specific register programming.
- Reserved symbols such as `UNIPHY_MACRO_CNTL_RESERVED*` still carry ABI/tooling value because driver tables or debug tooling may reference them by name.
