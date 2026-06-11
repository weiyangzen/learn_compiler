# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`
Chunk count: 5

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h/chunk-bc206e994049-00001-of-00005_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h/chunk-bc206e994049-00002-of-00005_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h/chunk-bc206e994049-00003-of-00005_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h/chunk-bc206e994049-00004-of-00005_research.md` |
| 5 | 1048576-1303511 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h/chunk-bc206e994049-00005-of-00005_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-bc206e994049-00001-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`

Purpose: C preprocessor register-offset map for AMD DPCS/DCIO display hardware, version `dpcs_4_2_2`. The visible chunk is a generated-style hardware header: it exposes numeric register addresses and indirect register indexes as `#define` constants, with no executable code.

Important symbols/configuration:
- Include guard: `_dpcs_4_2_2_OFFSET_HEADER`.
- License: `SPDX-License-Identifier: MIT`; AMD copyright.
- Direct MMIO-style register macros use `reg...` names with paired `..._BASE_IDX` values, almost all visible base indexes are `2`.
- Address blocks are documented by comments, e.g. `dpcssys_dpcssys_cr0_dispdec`, `dpcssys_pwrseq0_dispdec_pwrseq_dispdec`, `dpcssys_dpcs0_rdpcstx0_dispdec`, `dpcssys_dcio_dcio_dispdec`.
- Major visible register families:
  - `regDPCSSYS_CR0...CR4_*`: CR address/data windows.
  - `regPWRSEQ0_*`, `regPWRSEQ1_*`: panel power sequencing, GPIO power-sequence, PWM/backlight controls.
  - `regRDPCSTX0...4_*`: RDPCS transmitter control, clock, interrupt, PLL update, PHY control/fuse/debug registers.
  - `regDC_*`, `regDCIO_*`, `regUNIPHY*_*`: display IO clocks, link/channel crossbar, pinstraps, soft reset.
  - `regDC_GPIO_*`: DDC, HPD, AUX, power-sequence GPIO, pad strength, pullup/rx enable controls.
  - `regDCIO_UNIPHY1...4_UNIPHY_MACRO_CNTL_RESERVED*`: reserved macro-control slots mapped over contiguous address ranges.
- Indirect/indexed register macros use `ix...` names, beginning with `ixDPCSSYS_CR0_*`; these cover supervisor digital/analog PLL controls, lane TX/RX control/status, raw common/lane PCS/PMA/FSM/IRQ registers, and AON lane registers.
- The chunk ends mid-definition after `#define ix`, so the file is only partially visible here and the closing guard is not visible.

Dependencies: no includes or type dependencies are visible. This header depends on consumers knowing the AMD register-access conventions for `reg*`, `*_BASE_IDX`, and `ix*` constants.

Integration role: this is a hardware contract layer for AMD display driver code. Higher-level driver implementation can include it to read/write specific DPCS/DCIO registers without hard-coding raw numeric offsets. The `reg*` offsets appear to represent externally addressed register locations, while `ix*` symbols appear to name indirect CR-space indexes accessed through CR address/data registers.

Risks:
- Address constants are hardware/ASIC-specific; a wrong value can cause incorrect register access with display, power sequencing, link training, or PHY side effects.
- Many symbols intentionally share numeric ranges across block views, e.g. CR address/data windows and UNIPHY reserved ranges overlap visible RDPCSTX offsets. Consumers must use the correct block/register namespace.
- Macros are untyped and globally visible after inclusion, so name collisions or accidental arithmetic misuse are possible.
- Repetition across lanes and instances makes manual edits risky; this should be treated as generated data unless proven otherwise.
- Because this chunk is partial, completeness of the CR0 indexed map and the final include guard cannot be verified from the prompt.

Study notes:
- Read the file by address block first, not alphabetically.
- `regFOO` plus `regFOO_BASE_IDX` is the key direct-register pattern.
- `ixDPCSSYS_CR0_*` names are structured by sub-block: `SUP`, `LANE0..3`, `RAWCMN`, `RAWLANE0..3`, `RAWAONLANE*`.
- Lane register indexes follow regular strides: visible lane groups commonly start at `0x1000`, `0x1100`, `0x1200`, `0x1300` for CR0 lane views and `0x3000`, `0x3100`, `0x3200`, `0x3300` for raw lane views.

### Chunk 2: `chunk-bc206e994049-00002-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`

This chunk is a hardware register-offset header for AMD DRM DPCS 4.2.2 blocks. It defines `ix...` preprocessor constants mapping symbolic register names to hexadecimal indirect-register offsets. There are no functions, structs, includes, or executable logic visible here.

Important symbol groups visible:

- `ixDPCSSYS_CR0_*`: CR0 register offsets, including `RAWAONLANE0..3`, `RAWAONLANEX`, `SUPX`, `LANEX`, `RAWMEM`, and `RAWLANEX`.
- `ixDPCSSYS_CR1_*`: begins a new address block, documented as `dpcssys_cr1_rdpcstxcrind`, with base address `0x0`.
- CR1 groups include `SUP`, `LANE0..3`, `RAWCMN`, `RAWLANE0..3`, and partial `RAWAONLANE0..2`.
- Repeated lane-local offset layouts use regular ranges: for example CR1 `RAWLANE0` at `0x3000`, `RAWLANE1` at `0x3100`, `RAWLANE2` at `0x3200`, `RAWLANE3` at `0x3300`.
- Common register themes include MPLL control/status, SSC, RTUNE, TX/RX power control, CDR/VCO calibration, adaptation, DFE taps, IRQ control, PMA/PCS crossbar, firmware config, analog override/status, and debug/OCLA registers.

Dependencies are purely preprocessor-level: users include this header to refer to ASIC register offsets by name instead of literals. The chunk does not show the access macros, bitfield masks, or call sites, so the actual read/write mechanism is outside the visible code. The `ix` naming convention implies these constants are consumed by AMD register-access helpers elsewhere.

Integration role: this file is part of the AMD GPU display hardware interface. It is a source-level ABI against the ASIC register map: display/link bring-up, calibration, power-state transitions, signal detection, lane adaptation, and diagnostics depend on these numeric offsets matching hardware documentation exactly.

Risks:

- The file is likely generated or mechanically derived from hardware register metadata; manual edits are high risk.
- Duplicate-looking lane definitions are intentional address-space repetition, so deduplication would be inappropriate unless the generator supports it.
- Offset holes are visible, such as jumps around `0x0022` to `0x0024`, `0x005f` to `0x0061`, and larger block gaps; consumers must not assume contiguous registers.
- `LANEX`/`RAWAONLANEX` symbols appear to be generic lane aliases with separate offset ranges from numbered lanes; mixing them with numbered-lane offsets could target the wrong register window.
- The chunk begins and ends mid-file. The first visible line appears truncated or missing `#define`, and the final visible macro `ixDPCSSYS_CR1_RAWAONLANE2_DIG_TX_DCC_CONFIG` is cut off before its value, so this chunk alone is not parse-complete.

Study notes: treat this header as a map, not logic. The useful way to read it is by block prefix: controller (`CR0`/`CR1`), region (`SUP`, `LANE`, `RAWCMN`, `RAWLANE`, `RAWAONLANE`), lane number or `X`, then function. When tracing driver behavior, search for the exact macro names used in register reads/writes and pair this offset header with the corresponding mask/shift header if available.

### Chunk 3: `chunk-bc206e994049-00003-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`

This chunk is a generated-style AMDGPU register-offset header for DPCS 4.2.2 indirect register spaces. It contains only preprocessor constants mapping symbolic register names to hexadecimal offsets; there are no functions, types, includes, masks, or bitfield definitions visible here.

Important symbols are the dense `#define ixDPCSSYS_*` families. The visible chunk finishes part of `CR1` register definitions, including `CR1_RAWAONLANE3`, generic `CR1_RAWAONLANEX`, `CR1_SUPX`, `CR1_LANEX`, `CR1_RAWMEM`, and `CR1_RAWLANEX`. It then starts a new address block:

`// addressBlock: dpcssys_cr2_rdpcstxcrind`

From there it defines `CR2` equivalents beginning at base address `0x0`, including `CR2_SUP`, lane-specific `CR2_LANE0` through `CR2_LANE3`, `CR2_RAWCMN`, `CR2_RAWLANE0` through `CR2_RAWLANE3`, `CR2_RAWAONLANE0` through `CR2_RAWAONLANE3`, generic `CR2_RAWAONLANEX`, and the beginning of `CR2_SUPX`.

The naming scheme encodes hardware hierarchy and function: `SUP`/`SUPX` for supervisor/common PLL and analog controls, `LANE*`/`LANEX` for per-lane blocks, `RAWLANE*` for raw lane PCS/PMA/FSM/IRQ/CTL access, and `RAWAONLANE*` for always-on lane adaptation/calibration/status registers. Repeated offsets show structured lane spacing, for example `CR2_LANE1` at `0x1100`, `LANE2` at `0x1200`, `LANE3` at `0x1300`, and raw lane blocks at `0x3000`, `0x3100`, etc.

Dependencies are implicit: consumers must include this header and use the constants with AMDGPU register access helpers defined elsewhere. This file does not define access semantics, register widths, side effects, or bit layouts; those must come from paired mask/shift headers or hardware documentation outside this chunk.

Integration role is ABI/binary-tooling relevant because these numeric constants are the software contract to hardware MMIO/indirect register addresses. Any typo, duplicate where not intended, lane offset mismatch, or stale generated value could cause driver code to read/write the wrong hardware register.

Risks: the file is highly repetitive and easy to edit incorrectly by hand. Some lane variants are not identical in the visible chunk: `CR2_LANE0` and `CR2_LANE3` have fewer RX-related symbols than `LANE1`/`LANE2`, which may be intentional but should not be normalized without source evidence. The chunk begins and ends mid-file, so include guards, provenance comments, and surrounding address blocks are not visible.

Study notes: read these constants by prefix first, not linearly. Identify the address block (`CR1` vs `CR2`), then the scope (`SUP`, `LANE<n>`, `RAWCMN`, `RAWLANE<n>`, `RAWAONLANE<n>`), then the functional suffix (`MPLL`, `TX_PWRCTL`, `RX_ADPTCTL`, `IRQ_CTL`, `PCS_XF`, `PMA_XF`, etc.). For debugging, compare lane families by base offset plus suffix rather than by raw symbol names.

### Chunk 4: `chunk-bc206e994049-00004-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`

This chunk is a generated-style AMD GPU register-offset header for DPCS 4.2.2 blocks. It contains only C preprocessor `#define` constants mapping symbolic register names to hexadecimal register indices/offsets. There are no functions, types, includes, guards, or bitfield masks visible in this slice.

Important symbols are grouped by hardware address blocks and prefixes:

- `ixDPCSSYS_CR2_*`: tail of the CR2 register map, including `SUPX`, `LANEX`, `RAWMEM`, and `RAWLANEX` offsets.
- `ixDPCSSYS_CR3_*`: start and large portion of the CR3 register map, introduced by:
  - `// addressBlock: dpcssys_cr3_rdpcstxcrind`
  - `// base address: 0x0`
- CR3 groups include common/supervisor registers (`SUP`, `SUPX`), per-lane logical registers (`LANE0` through `LANE3`), raw common/lane blocks (`RAWCMN`, `RAWLANE0` through `RAWLANE3`), always-on lane blocks (`RAWAONLANE0` through `RAWAONLANE3`, `RAWAONLANEX`), and broadcast-style `LANEX`/`SUPX` register aliases.

The numeric layout is highly regular. Per-lane CR3 logical blocks use offsets such as `0x1000`, `0x1100`, `0x1200`, `0x1300`, while raw lanes use `0x3000`, `0x3100`, `0x3200`, `0x3300`. Always-on lane blocks similarly use `0x4000`, `0x4100`, `0x4200`, `0x4300`, with `RAWAONLANEX` at `0x7000`. `SUPX` and `LANEX` appear to provide extended or broadcast aliases at `0x8000` and `0x9000`.

The visible register names cover PHY/display-link control areas: MPLL A/B controls, spread-spectrum clocking, clock/reset timing, RTUNE calibration, TX/RX power states, DCC DAC control, RX VCO calibration, CDR/DPLL, RX adaptation/DFE/CTLE/VGA status, statistics counters, interrupt control and clear registers, PMA/PCS crossbar interfaces, firmware configuration, signal detect calibration, and analog TX/RX override/status registers.

Dependencies are implicit rather than expressed in this chunk. Consumers are expected to include this header and use these constants with AMDGPU/DAL register-access helpers elsewhere. The `ix...` naming convention is ABI/tooling-relevant because generated register-access code often depends on exact macro names matching adjacent mask/shift headers or hardware register databases.

Integration role: this file is a hardware register map, not executable logic. It bridges driver code to ASIC-specific DPCS indirect register addresses. Correctness depends on exact macro spelling and numeric values; even a single wrong offset can redirect reads/writes to unrelated PHY control registers.

Risks and caveats:

- The chunk starts mid-file with `CR2_SUPX_ANA_MPLLA_CTR1 0x804c` lacking the visible `#define ixDPCSSYS_` prefix, likely because the excerpt begins in the middle of a line or immediately after a truncated line.
- The chunk ends mid-line at `ixDPCSSYS_CR3_LANEX_DIG_ANA_TX_DCC_DAC_OVRD_OUT_2`, so the final macro value is not visible here.
- Many blocks are repeated with small offset deltas; manual edits would be error-prone. This should be treated as generated register data unless surrounding files prove otherwise.
- `RESERVED*` names still map to concrete offsets. Driver code should avoid relying on reserved registers unless hardware documentation explicitly allows it.
- No bit masks or field shifts are visible, so these constants identify register locations only, not valid field encodings.

Study notes: read the prefixes structurally. `CR2`/`CR3` identify the DPCS instance or register-map segment; `SUP`, `LANE<n>`, `RAW*`, and `*X` identify common, per-lane, raw, or broadcast-style views; suffixes identify functional areas such as `MPLL`, `TX_PWRCTL`, `RX_ADPTCTL`, `IRQ_CTL`, `PCS_XF`, and `PMA_XF`. For any behavioral analysis, pair this offset header with the corresponding mask/shift header and the driver code that invokes register reads/writes.

### Chunk 5: `chunk-bc206e994049-00005-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`

Partial view of a generated-style AMDGPU DPCS register offset header. This chunk is almost entirely C preprocessor constants mapping symbolic register names to hexadecimal indirect register offsets for DPCS CR3/CR4 blocks. It contains no functions, structs, masks, or executable logic.

Important symbols are grouped by hardware/register address spaces:

- `ixDPCSSYS_CR3_*`: tail end of CR3 lane/raw-lane definitions.
- `ixDPCSSYS_CR4_*`: main visible section, starting with `// addressBlock: dpcssys_cr4_rdpcstxcrind` and `base address: 0x0`.
- `SUP`, `SUPX`: supervisor/common digital and analog PLL, SSC, RTUNE, bandgap, clock/reset, and MPLL power/control offsets.
- `LANE0` through `LANE3`: per-lane TX/RX power, calibration, CDR, adaptation, status, analog override, and DCC-related offsets.
- `RAWCMN`, `RAWLANE0` through `RAWLANE3`, `RAWAONLANE0` through `RAWAONLANE3`: raw common, raw lane, and always-on lane register windows.
- `LANEX`, `RAWLANEX`, `RAWAONLANEX`: X/broadcast-style lane aliases using high offset ranges such as `0x9000`, `0xe000`, and `0x7000`.

Integration role: this header supplies numeric register offsets for AMD display/PHY code elsewhere in the DRM driver. Callers likely include it through ASIC register access layers that combine these offsets with base indices and register read/write helpers. The file itself only names locations; bit meanings must come from companion mask/shift headers or hardware documentation not visible here.

The most notable hand-written-looking section is at the end:

```c
//TODO: verify this still applies to DCN315
//[Note] Hack. RDPCSPIPE only has 2 instances.
#define regRDPCSPIPE0_RDPCSPIPE_PHY_CNTL6 0x2d73
...
#define regRDPCSPIPE4_RDPCSPIPE_PHY_CNTL6 0x2d73
```

This aliases five logical `RDPCSPIPE*_PHY_CNTL6` names onto two physical offsets, alternating between `0x2d73` and `0x2e4b`, all with `BASE_IDX 2`. That is a maintenance risk: code assuming five unique instances may silently program one of only two real registers. The inline TODO also flags uncertainty for DCN315.

Risks and study notes:

- The chunk begins mid-line with a dangling `0x90c3`, so the first visible token is incomplete due to chunking and should not be treated as a standalone definition.
- These constants are ABI/hardware-contract sensitive. A wrong value can misprogram PHY, PLL, lane adaptation, interrupt, or calibration hardware.
- Many register groups are repetitive with predictable `+0x100` lane spacing, but not all lanes expose the same visible RX definitions in this chunk; avoid assuming symmetry without checking the full file.
- `RESERVED*` names are present; using them directly would need hardware-specific justification.
- No validation exists in this header. Correctness depends on generation inputs or hardware register specs outside this chunk.
