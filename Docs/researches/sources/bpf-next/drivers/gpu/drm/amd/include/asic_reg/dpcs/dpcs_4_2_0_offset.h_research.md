# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`
Chunk count: 5

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h/chunk-e7f9cd97bde2-00001-of-00005_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h/chunk-e7f9cd97bde2-00002-of-00005_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h/chunk-e7f9cd97bde2-00003-of-00005_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h/chunk-e7f9cd97bde2-00004-of-00005_research.md` |
| 5 | 1048576-1304883 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h/chunk-e7f9cd97bde2-00005-of-00005_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-e7f9cd97bde2-00001-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`

This chunk is the beginning of an AMDGPU DRM ASIC register-offset header for DPCS 4.2.0. It contains only preprocessor constants: no functions, types, inline helpers, or executable logic. Its purpose is to provide symbolic names for memory-mapped display/PHY register offsets and indirect CR register indices used by AMD display driver code.

Important symbols are grouped by hardware address block comments. The file starts with include guard `_dpcs_4_2_0_OFFSET_HEADER`, then defines direct MMIO-style `reg*` offsets plus paired `*_BASE_IDX` constants, almost always set to `2`. Visible direct-register groups include:

- `DPCSSYS_CR0` through `DPCSSYS_CR4` address/data registers.
- `PWRSEQ0` and `PWRSEQ1` panel power sequencing, GPIO, backlight PWM, delays, reference dividers, and spare registers.
- `RDPCSTX0` through `RDPCSTX4` DisplayPort PCS TX control, clock, interrupt, PHY control, fuse, debug, scratch, SRAM, PLL update, and override registers.
- `DCIO` common display I/O registers for ref clocks, UNIPHY link/channel controls, pinstraps, intercept state, GPIO pad controls, HPD/DDC/AUX, power sequence enables, and soft reset.
- `DCIO_UNIPHY1` through `DCIO_UNIPHY4` reserved macro control ranges.

The second major visible region defines indirect CR indices using `ixDPCSSYS_CR0_*`. These cover CR0 supervisor digital/analog PLL and bandgap controls, lane-specific TX/RX power/calibration/status blocks, raw common registers, raw lane PCS/FSM/IRQ/PMA/TX/RX control blocks, and the start of raw always-on lane registers. Address patterns are highly regular: lane blocks use offsets like `0x1000`, `0x1100`, `0x1200`, `0x1300`, and raw lanes use `0x3000`, `0x3100`, `0x3200`, `0x3300`.

Dependencies are implicit: consumers must include this header alongside matching mask/shift headers and AMDGPU register access helpers. This file by itself supplies numeric addresses only; bitfield meanings are not visible here.

Integration role is hardware binding. Driver code can use these constants to access exact ASIC registers without hard-coded literals. The `reg*` names likely feed MMIO register access paths, while `ix*` names identify indirect CR-space addresses reached through CR address/data registers such as `regDPCSSYS_CR0_DPCSSYS_CR_ADDR` and `regDPCSSYS_CR0_DPCSSYS_CR_DATA`.

Risks are mostly correctness and maintainability risks from generated hardware tables. A wrong offset, duplicated alias, or mismatched `BASE_IDX` could cause writes to the wrong display PHY, power sequencing, or GPIO register. Several visible numeric ranges intentionally overlap across differently named blocks, for example `RDPCSTX1_*` and `DCIO_UNIPHY1_*` both occupy `0x2a08`-style addresses, so users must understand the address block context. The chunk ends mid-definition at `ixDPCSSYS_CR0_RAWAONLANE0_DIG_RX_PHSADJ_LIN`, so this is not a complete view of the header.

Study notes: treat this as ABI-like hardware interface data, not normal hand-authored logic. Preserve exact names and values when editing. Compare changes against vendor register specs or generated sources, and check companion mask/shift headers before interpreting any field. The regular lane/address patterns are useful for orientation but should not be used to invent missing constants.

### Chunk 2: `chunk-e7f9cd97bde2-00002-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`

This chunk is a register-offset header for AMD DPCS 4.2.0 hardware blocks. It contains only preprocessor constants mapping symbolic register names to hexadecimal indirect-register offsets, with no functions, structs, includes, or logic visible in this partial view.

Important symbols are the many `ixDPCSSYS_*` macros. The visible portion finishes part of the `CR0` block, then starts `// addressBlock: dpcssys_cr1_rdpcstxcrind` with `// base address: 0x0`. Major visible groups include `CR0_RAWAONLANE0..3`, `CR0_RAWAONLANEX`, `CR0_SUPX`, `CR0_LANEX`, `CR0_RAWMEM`, `CR0_RAWLANEX`, then `CR1_SUP`, `CR1_LANE0..3`, `CR1_RAWCMN`, `CR1_RAWLANE0..3`, and `CR1_RAWAONLANE0..2` before the chunk cuts off. Lane-local register groups use regular stride patterns, commonly `0x100` per lane, for example `CR1_RAWLANE0` at `0x3000`, `RAWLANE1` at `0x3100`, and so on.

The constants cover display PHY/link control areas: MPLL and SSC configuration, reference clocks, power timing, TX/RX override paths, RX CDR/DPLL/VCO calibration, adaptation and DFE status, PCS/PMA bridge registers, IRQ status/clear/mask registers, firmware/config/status IDs, analog TX/RX controls, RTUNE, DCC, OCLA, and raw memory/ROM/RAM windows.

Dependencies are purely C preprocessor-level: consumers include this header and use the macro names as numeric offsets. No bit masks or field definitions are visible here, so bit-level access likely depends on companion mask/shift headers or caller-side constants not shown in this chunk.

Integration role is ABI/binary-tooling relevant because these numeric offsets are the contract between driver code and hardware register space. Any consumer using AMDGPU DRM DPCS register access needs these exact values to read, write, poll, or dump the intended hardware registers.

Risks: the file appears generated or hardware-spec-derived, so manual edits are high risk. Duplicate-looking lane templates must preserve exact per-lane offsets. Missing or shifted constants can silently target the wrong hardware register. This chunk is partial, starting mid-definition context and ending mid-macro, so include guards, generation metadata, earlier `CR0` registers, and later `CR1` entries are unavailable for review.

Study notes: read macro names by hierarchy: `DPCSSYS` block, `CR0`/`CR1` instance, sub-block such as `SUP`, `LANE`, `RAWLANE`, `RAWAONLANE`, then functional area and register name. The `X` variants such as `LANEX` and `RAWLANEX` appear to define generic lane-address templates separate from numbered lane instances.

### Chunk 3: `chunk-e7f9cd97bde2-00003-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`

This chunk is a generated-style AMDGPU DRM register-offset header for DPCS 4.2.0. It contains only C preprocessor `#define` constants mapping symbolic register names to hexadecimal offsets for DPCS CR register blocks. There are no functions, structs, bit masks, or executable logic in the visible portion.

Important symbol families include `ixDPCSSYS_CR1_*` and `ixDPCSSYS_CR2_*`. The visible CR1 tail covers `RAWAONLANE3`, `RAWAONLANEX`, `SUPX`, `LANEX`, `RAWMEM`, and `RAWLANEX` regions. The chunk then starts a new address block comment, `dpcssys_cr2_rdpcstxcrind`, with base address `0x0`, followed by extensive `ixDPCSSYS_CR2_*` offsets for `SUP`, `LANE0` through `LANE3`, `RAWCMN`, `RAWLANE0` through `RAWLANE3`, `RAWAONLANE0` through `RAWAONLANE3`, `RAWAONLANEX`, and `SUPX`.

The register naming exposes hardware domains: `SUP`/`SUPX` for common supervisor/PLL/control registers, `LANE*` and `LANEX` for per-lane or lane-template registers, `RAWLANE*` for raw PCS/PMA/FSM/IRQ lane controls, `RAWAONLANE*` for always-on receiver adaptation and calibration registers, and `RAWCMN` for common raw controls. Repeated groups cover MPLL A/B setup, SSC spread-spectrum settings, RTUNE calibration, TX/RX power states, DCC calibration, CDR/VCO calibration, RX adaptation/DFE state, signal detect, IRQ clear/mask registers, PCS/PMA override paths, and analog TX/RX controls.

Dependencies are implicit: consumers must include this header and use these constants with AMDGPU register-access helpers defined elsewhere. The `ix` prefix suggests indirect-indexed register addressing rather than ordinary C symbols. This file is part of the hardware ABI surface between the driver and AMD display PHY/DPCS blocks: changing a value changes which hardware register is read or written.

Integration role is low-level and foundational. Higher-level display, link-training, PHY bring-up, debugging, or firmware-assist code can refer to stable symbolic names instead of literal offsets. The lane layout is regular: many lane groups use `0x100` spacing, for example CR2 `LANE1` at `0x1100`, `LANE2` at `0x1200`, and raw lanes at `0x3100`, `0x3200`, etc. `LANEX`/`RAWLANEX` and `RAWAONLANEX` appear to provide generic or broadcast/template offsets distinct from concrete numbered lanes.

Risks: this is likely generated from hardware register specs, so manual edits are high risk. Offset gaps are visible and should not be assumed erroneous. Some names repeat semantic fields across CR1 and CR2 with identical numeric offsets but different prefixes, so tooling must keep the full macro name. This chunk begins and ends mid-file, so include guards, licensing, earlier CR1 definitions, and later CR2 definitions are not visible. Bit meanings are not present here; mask/shift headers or register documentation are needed before interpreting field contents.

Study notes: read these constants by prefix taxonomy first, not linearly. Separate the register address block (`CR1` vs `CR2`), the hardware scope (`SUP`, `LANE`, `RAWCMN`, `RAWLANE`, `RAWAONLANE`), then the function (`MPLL`, `TX_PWRCTL`, `RX_ADPTCTL`, `IRQ_CTL`, etc.). For binary tooling or trace decoding, preserve exact macro names because the suffix alone is often reused across lanes and blocks.

### Chunk 4: `chunk-e7f9cd97bde2-00004-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`

This chunk is a generated-style AMDGPU ASIC register offset header. It contains only C preprocessor `#define` constants mapping symbolic DPCS/DPCSSYS register names to hexadecimal indirect-register offsets. The visible slice is not a standalone compilable view: it begins after a partially cut macro value (`0x804c`) and ends mid-symbol at `ixDPCSSYS_CR3_LANEX_DIG_ANA_TX_`.

Important visible symbol families:

- `ixDPCSSYS_CR2_*`: tail of the CR2 register map, including `SUPX`, `LANEX`, `RAWMEM`, and `RAWLANEX` regions.
- `ixDPCSSYS_CR3_*`: start and large middle of the CR3 register map under the visible address block comment `dpcssys_cr3_rdpcstxcrind`, base address `0x0`.
- CR3 region layout visible in offsets:
  - `SUP_*` at `0x0000` range for supervisor/common digital and analog MPLL/RTUNE/BG controls.
  - `LANE0..LANE3_*` around `0x1000`, `0x1100`, `0x1200`, `0x1300`.
  - `RAWCMN_*` around `0x2000`.
  - `RAWLANE0..RAWLANE3_*` around `0x3000`, `0x3100`, `0x3200`, `0x3300`.
  - `RAWAONLANE0..RAWAONLANE3_*` around `0x4000`, `0x4100`, `0x4200`, `0x4300`.
  - Generic/indexed forms `RAWAONLANEX_*`, `SUPX_*`, and `LANEX_*` around `0x7000`, `0x8000`, and `0x9000`.

The constants cover hardware blocks for MPLL A/B control, spread-spectrum clocking, reference clock and power-up timing, RTUNE calibration/status, lane TX/RX power states, VCO calibration, CDR/DPLL, RX adaptation and DFE status, analog TX/RX override/status, PCS/PMA transfer interfaces, FSM monitors, IRQ status/clear/mask registers, SRAM/ROM windows, and firmware/config/status fields.

There are no functions, types, bit masks, includes, or runtime logic in this chunk. Integration is by inclusion from AMDGPU display/link code or generated register-access helpers that need stable symbolic names for hardware offsets. The dependency direction is outward: code depends on these macros, while this header itself depends only on the C preprocessor.

Risks and study notes:

- These values are hardware ABI: changing names or offsets can silently break register programming.
- Numeric gaps are present and likely meaningful; consumers must not assume dense contiguous ranges.
- Similar lane blocks repeat with fixed offset strides, but lane-specific omissions exist in the visible text, so avoid deriving all registers mechanically from one lane without checking the table.
- This file provides offsets only, not field definitions; bit-level interpretation must come from matching mask/shift headers or hardware docs outside this chunk.
- The `LANEX`, `SUPX`, and `RAW*X` forms appear to be generic/indexed aliases for repeated blocks, useful when driver code computes per-lane/per-instance access.

### Chunk 5: `chunk-e7f9cd97bde2-00005-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`

This chunk is a generated-style AMD GPU register offset header for DPCS 4.2.0. It exposes C preprocessor constants mapping symbolic register names to numeric offsets for DPCS PHY/display-port clock/serdes control blocks. The visible portion transitions from CR3 lane/raw register definitions into the full `dpcssys_cr4_rdpcstxcrind` address block, then ends with bitfield metadata and register aliases for `RDPCSPIPE*_RDPCSPIPE_PHY_CNTL6`.

Important symbols are the many `ixDPCSSYS_CR4_*` offset macros. They are organized by block and lane: `SUP`/`SUPX` common supervisor blocks, `LANE0` through `LANE3`, wildcard-style `LANEX`, `RAWLANE0` through `RAWLANE3`, `RAWLANEX`, `RAWAONLANE0` through `RAWAONLANE3`, and `RAWAONLANEX`. Address ranges are structured: CR4 lane blocks use `0x1000`-style spacing, raw lane blocks use `0x3000`-style spacing, always-on raw lanes use `0x4000`-style spacing, and wildcard `X` aliases use high ranges such as `0x7000`, `0x9000`, and `0xe000`.

The final non-offset section defines field shifts and masks for `RDPCSPIPE0_RDPCSPIPE_PHY_CNTL6` and `RDPCSPIPE1_RDPCSPIPE_PHY_CNTL6`: `RDPCS_PHY_DPALT_DP4`, `RDPCS_PHY_DPALT_DISABLE`, and `RDPCS_PHY_DPALT_DISABLE_ACK` at bit positions `0x10`, `0x11`, and `0x12`, with masks `0x00010000L`, `0x00020000L`, and `0x00040000L`. It then defines register offsets and base indices for `regRDPCSPIPE0` through `regRDPCSPIPE4`; a visible comment says this is a hack because RDPCSPIPE has only two instances, so instances 2 and 4 alias pipe 0 and instance 3 aliases pipe 1.

Dependencies are purely preprocessor-level: this header supplies constants to other AMD DRM code and does not include functions, types, or external headers in the visible chunk. Its integration role is ABI/binary-tooling relevant because these numeric offsets and bit masks are the contract used by low-level register access macros to read/write hardware blocks.

Main risks are silent hardware misprogramming from any incorrect offset, alias, mask, or shift. The explicit RDPCSPIPE alias hack is especially important: code iterating over more than two logical pipe indices may intentionally map back to the two physical instances, but misuse could make different logical pipes write the same physical register. Study this file as a register map, not algorithmic code: verify patterns by block/lane numbering, preserve generated naming, and avoid hand-editing constants unless checked against the authoritative hardware register specification.
