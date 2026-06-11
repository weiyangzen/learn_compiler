# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/bif/bif_3_0_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/bif/bif_3_0_sh_mask.h`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/bif/bif_3_0_sh_mask.h/chunk-59b4ba867564-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/bif/bif_3_0_sh_mask.h/chunk-59b4ba867564-00002-of-00003_research.md` |
| 3 | 524288-558393 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/bif/bif_3_0_sh_mask.h/chunk-59b4ba867564-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-59b4ba867564-00001-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/bif/bif_3_0_sh_mask.h`

Purpose: this header is a register bitfield catalog for AMD `bif` 3.0 hardware. It contains only preprocessor constants, mainly `..._MASK` and `...__SHIFT` pairs, so driver code can pack/unpack hardware register fields without hardcoding literal bit positions.

Important symbols/configuration: the file starts with include guard `BIF_3_0_SH_MASK_H` and then defines many field macros grouped by register family. Visible families include top-level BIF/BACO/control registers such as `BACO_CNTL`, `BIF_DEBUG_CNTL`, `BIF_RESET_EN`, `BUS_CNTL`, `INTERRUPT_CNTL`, `MM_INDEX`, `CONFIG_CNTL`; scratch/status/configuration registers such as `BIOS_SCRATCH_*`, `BIF_SCRATCH*`, `BIF_PERFMON_CNTL`; and very large PHY-facing blocks for `PB0_*` and later `PB1_*`, covering global control, PLL override/status, PIF sequencing/powerdown, per-lane RX/TX control, and SCI status overrides. The naming convention is consistent: `REGISTER__FIELD_MASK` gives the bitmask, `REGISTER__FIELD__SHIFT` gives the field offset.

Dependencies: this chunk has no functions, structs, or includes beyond the guard, so it is self-contained as a macro table. In practice it must be consumed by code that already knows register addresses and performs MMIO/register read-modify-write operations, but those address definitions and access helpers are not visible here. The heavy duplication across `PB0_*` and `PB1_*` suggests this file is meant to be machine-generated from hardware register descriptions.

Integration role: this is hardware interface glue. It standardizes the bit layout for bus interface, reset, debug, power-management, PLL, RX, TX, and per-lane PHY state registers. Any driver logic configuring BACO, PCIe lane behavior, PHY power states, RX adaptation, TX coefficients, or debug muxing would rely on these macros to preserve register ABI correctness.

Risks: the file is large, repetitive, and entirely macro-based, so misuse is easy and type safety is nonexistent. A wrong mask/shift pair would silently program the wrong hardware bits. The repeated per-lane/per-block definitions (`PB0_RX_LANE*`, `PB0_TX_LANE*`, `PB1_*`) increase copy/paste and maintenance risk if generation is ever bypassed. Because this chunk is only part 1 of 3 and ends mid-definition stream (`PB1_GLB_SCI_STAT_OVRD_REG4...`), it should be treated as partial coverage of the header.

Study notes: read this as a schema, not logic. The fastest way to navigate it is by prefix:
`BACO_`/`BIF_` for bus-interface control,
`PB0_`/`PB1_` for PHY blocks,
`RX_`/`TX_`/`PLL_`/`PIF_` for subsystem,
and `LANE<n>` for per-lane overrides/status.
When reviewing driver code against this file, look for the common pattern `(value << ...__SHIFT) & ..._MASK` on writes and `(reg & ..._MASK) >> ...__SHIFT` on reads.

### Chunk 2: `chunk-59b4ba867564-00002-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/bif/bif_3_0_sh_mask.h`

This chunk is a generated bitfield-definition header for the AMD BIF/PCIe block. It does not implement logic; it supplies `*_MASK` and `*__SHIFT` macros so driver code can pack/unpack MMIO register fields for link, PHY, PLL, lane, power, and debug registers.

Important visible symbol families:
- `PB1_*`: per-block/per-lane PHY-side controls.
  - `PB1_PIF_*` covers interface control, lane pairing, powerdown, overrides, sequencer state, and Tx/Rx PHY status.
  - `PB1_PLL_LC*` and `PB1_PLL_RO*` cover LC/RO PLL control and SCI override fields.
  - `PB1_RX_GLB_*`, `PB1_RX_LANE*_*` define receiver adaptation, CDR/DFE/FOM timing, equalization, power, SCI overrides, and per-lane analog/debug knobs.
  - `PB1_TX_GLB_*`, `PB1_TX_LANE*_*` define transmit coefficient tables, lane skew grouping, driver tap/enable overrides, SCI overrides, and per-lane PRBS/display/invert/swing controls.
- `PCIE_*` / `PCIEP_*`: core PCIe controller and port registers.
  - Link training/config: `PCIE_LC_*`, `PCIE_LC_SPEED_CNTL`, `PCIE_LC_LINK_WIDTH_CNTL`, `PCIE_LC_TRAINING_CNTL`, `PCIE_LC_CNTL[2-5]`.
  - Error/interrupt/debug: `PCIE_ERR_CNTL`, `PCIE_INT_*`, `PCIE_DEBUG_CNTL`, `PCIE_HW_DEBUG`, `PCIEP_HW_DEBUG`.
  - Performance/diagnostics: `PCIE_PERF_*`, `PCIE_PRBS_*`, `PCIE_P_*`.
  - Flow control / config / payload sizing: `PCIE_CONFIG_CNTL`, `PCIE_FC_*`, `PCIE_CI_CNTL`, `PCIE_CNTL*`.

Dependencies and integration role:
- These macros are meant to be used with companion register-address headers and low-level register access helpers elsewhere in the AMD DRM stack.
- The naming convention implies direct hardware-programming use during PCIe bring-up, link-width/speed negotiation, Gen1/2/3 equalization, lane power management, SCI state override handling, and board/debug tooling.
- Repeated per-lane forms (`_0` through `_15`) show the driver is expected to program individual lanes as well as grouped x1/x2/x4/x8/x16 behavior.

Risks visible from the chunk:
- No type safety or helper abstractions: callers must correctly apply `MASK`/`SHIFT`, so off-by-one or wrong-register mistakes are easy and hardware-visible.
- Many fields are generation-sensitive (`GEN1/GEN2/GEN3`) and lane-sensitive; using the wrong macro set could silently misprogram training/equalization.
- The header exposes many override/debug bits (`*_OVRD_*`, hidden-reg decoding controls, PRBS, PLL power/freq overrides) that are powerful but risky outside tightly controlled sequencing.
- This is a partial chunk: it begins mid-definition and ends mid-definition, so it is not self-sufficient and should not be treated as a complete parseable unit.

Study notes:
- Read this as a register map vocabulary, not executable code.
- The useful pattern is: find a register name family, then pair `..._MASK` with `...__SHIFT` to identify field width and bit position.
- The strongest clusters in this chunk are PCIe link control/training and PB1 Tx/Rx/PLL lane programming; those are likely the highest-value areas to cross-reference with actual register writes in driver code.

### Chunk 3: `chunk-59b4ba867564-00003-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/bif/bif_3_0_sh_mask.h`

This chunk is the tail of a generated register bitfield header for the AMD BIF/PCIe block, defining `MASK` and `SHIFT` macros for hardware register fields. It contains no executable logic; its purpose is to give driver code compile-time constants for packing/unpacking MMIO register values.

Important visible symbol groups:
- `PCIE_PRBS_*`: PRBS test/status/error-count fields for link test and diagnostics, including enable/mode/rate/lock/error counters.
- `PCIEP_STRAP_*` and `PCIE_STRAP_*`: strap/configuration bitfields for PCIe capabilities and link behavior such as lane negotiation, reverse lanes, MSI/AER/ACS/ATS/PASID/page-request enablement, compliance/test toggles, and addressing features.
- `PCIE_RX_*` and `PCIE_TX_*`: receive/transmit control and status fields covering error-ignore policy, completion timeout settings, flow-control credits, sequence numbers, replay/ACK timing, requester ID, and vendor-specific payload bits.
- `PEER*_FB_OFFSET_*`, `PEER_REG_RANGE*`: peer framebuffer/register-window configuration fields.
- `SLAVE_*`: slave hang detection/protection and request-credit allocation fields.
- `SMBCLK_PAD_CNTL`, `SMBDAT_PAD_CNTL`, `SMBUS_BACO_DUMMY`: SMBus pad electrical/control settings and dummy data register.

Dependencies and integration role:
- This header depends on consumers having matching register address definitions elsewhere; this chunk only provides field masks/shifts, not register offsets.
- It is meant to be included by low-level AMDGPU/DRM code that reads/writes BIF/PCIe registers and needs exact field encodings.
- The repeated `NAME_MASK` / `NAME__SHIFT` convention implies use with generic bitfield helpers or open-coded masking/shifting in driver paths.

Risks and caveats:
- Hardware-facing constants are brittle: using the wrong macro or touching `RESERVED` bits can misprogram the device.
- Several fields are full-width (`0xffffffffL`), so callers must know whether the whole register is safe to overwrite.
- Semantics are not self-describing; names like `*_EN`, `*_DIS`, `*_OVERRIDE`, and timeout/credit fields need external register documentation or surrounding call sites to use correctly.
- This is a partial file view ending at `#endif`, so earlier register groups and any comments/generation provenance are not visible here.

Study notes:
- Treat this as data, not behavior: the useful analysis comes from grouping prefixes by subsystem.
- The largest functional areas in this chunk are PCIe test/strap control and RX/TX flow-control bookkeeping, which likely matter most when tracing link bring-up, error handling, or virtualization-related PCIe features.
- Presence of PASID/ATS/page-request/ACS/AER straps suggests this block exposes PCIe advanced capability configuration at the register level.
