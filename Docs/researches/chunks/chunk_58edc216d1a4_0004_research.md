# Chunk Research: chunk_58edc216d1a4_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 7217-9832

## Scope

This chunk is a middle slice of the generated DCN 3.1.6 register shift/mask header. It contains C preprocessor constants only: `#define` macros for hardware register bitfield shifts and masks. There are no functions, structs, enums, inline helpers, or executable statements in this range.

The range starts in the DWB output-gamma RAM A area, immediately after the `DWB_OGAM_RAMA_OFFSET_B` comment and `__SHIFT` macro from the previous chunk. It ends at `DCN_VM_LOCAL_HBM_ADDRESS_START`, before the related `DCN_VM_LOCAL_HBM_ADDRESS_END`, HBM lock-control, and later SDPIF security-level fields that continue in the next chunk.

Visible address blocks and families include DWB OGAM RAM A/B region descriptors, DC performance monitor blocks 3-5, legacy VGA/MMHUBBUB and MCIF writeback controls, MMHUBBUB memory/clock/power controls, HDA/Azalia controller/root/stream/endpoint fields, DCHUBBUB arbitration/watermark/timeout/performance fields, and the beginning of DCHUBBUB SDPIF/VM aperture fields.

## APIs And Data Defined

- The public API surface is a set of macros named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- This chunk contains 2,095 visible `#define` lines: 1,047 shift macros and 1,048 mask macros across 390 visible register groups. The one extra mask is caused by the chunk starting at `DWB_OGAM_RAMA_OFFSET_B__DWB_OGAM_RAMA_OFFSET_B_MASK` after its matching shift macro.
- Field positions are encoded as small hexadecimal shift constants, for example `DCHUBBUB_ARB_HOSTVM_CNTL__DCHVM_ERROR_STATUS__SHIFT`.
- Field widths and bit positions are encoded as hexadecimal masks with `L` suffixes, for example `DCHUBBUB_ARB_HOSTVM_CNTL__DCHVM_ERROR_STATUS_MASK`.
- DWB OGAM RAM A/B fields define per-channel start, base, slope, end, offset, and region table fields. Region pairs `0_1` through `32_33` use repeated `LUT_OFFSET` and `NUM_SEGMENTS` fields.
- DC perfmon blocks `DC_PERFMON3_*`, `DC_PERFMON4_*`, and `DC_PERFMON5_*` expose repeated counter control, counter state, perfmon control, counter value, high, and low fields.
- VGA/MMHUBBUB fields cover render control, sequencer reset, mode control, surface pitch/base-address, cache/HDP controls, per-display `D1VGA_CONTROL` through `D6VGA_CONTROL`, status/interrupt registers, source selection, and QoS.
- MCIF writeback fields cover software buffer-manager control/status, buffer pitch, four buffer status/status2 groups, Y/C buffer addresses and high address halves, luma/chroma sizes, buffer resolutions, SCLK/P-state controls, VMID/min-TTO, and VCE/QoS control.
- MMHUBBUB fields cover writeback watermarks, warmup configuration/control/status and address range fields, memory power control/status, clock control, soft reset, DMU interface errors, client unit ID, and warmup VMID control.
- Azalia/HDA fields cover controller clock gating, DTOs, DMA controls, CRC controls/results, memory power status/control, codec root parameters, function power/reset/response controls, port connectivity, GTC group offsets, stream index/data pairs for streams 0-15, endpoint index/data pairs for output endpoints 0-7, and input endpoint index/data pairs 0-7.
- DCHUBBUB fields cover arbitration outstanding request limits, saturation/QoS forcing, DRAM state control, four watermark sets A-D, host VM error control/status, watermark change control, timeout enable/status/interrupts, global timer, surface-check address pairs, VTG controls, soft reset, clock/DCFCLK gating, latency/performance measurement, FMON, debug index/data, SDPIF credit/error/force-snoop/security controls, force-IO status, framebuffer/AGP aperture fields, and local HBM address start.

## Control Flow

There is no direct runtime control flow in this chunk. The macros are compile-time constants consumed by AMD display driver code through generated register tables and token-pasting access helpers.

The typical consuming flow is:

1. DCN 3.1.6 display code includes this header together with the matching offset header.
2. Register-table macros paste a symbolic register and field name into the `REG__FIELD__SHIFT` and `REG__FIELD_MASK` macro names.
3. Read/modify/write helpers use the shift and mask to place, extract, update, or test bitfields in MMIO register values.
4. Those helpers then read from or write to the register offsets defined in the companion `dcn_3_1_6_offset.h` header.

This chunk affects control flow only indirectly. For example, a wrong status mask can make polling code miss a hardware condition, a wrong clear bit can fail to acknowledge an interrupt or sticky status, and a wrong enable bit can change later hardware behavior.

## State And Data Effects

- The chunk itself has no mutable state and performs no hardware access.
- Its constants describe mutable hardware state owned by the display, writeback, audio, hubbub, memory-interface, VM, and performance-monitor blocks.
- DWB OGAM macros affect how consumers program gamma RAM region layouts and per-channel piecewise-expansion parameters.
- Perfmon and FMON fields affect measurement control and readback state, including counter selection, enable/status, overflow/state bits, frame-window settings, and latency FIFO-level readback.
- VGA, MCIF, MMHUBBUB, and DCHUBBUB fields affect display memory fetch/writeback behavior, outstanding request limits, watermarks, self-refresh/DRAM-clock-change permissions, memory power state, reset/clock gating, timeout detection, VM aperture interpretation, and debug/status clear flows.
- Azalia/HDA fields affect display audio DMA, stream and endpoint programming, codec/root control state, CRC generation/checking, and memory power gating.
- Several macros represent sticky status or write-one-to-clear style fields by name, such as `*_STATUS_CLEAR`, `*_INT_CLEAR`, `*_OVERFLOW_CLEAR`, `*_ERROR_STATUS_CLEAR`, and `*_STATUS_STICKY`; the exact side effects are in hardware/consumer code, not in this header.

## Dependencies

- The companion offset header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h` supplies the register offsets and base indexes for these shift/mask names.
- Consumers depend on exact macro spellings because AMD display register access code commonly uses token pasting to build `REG__FIELD__SHIFT` and `REG__FIELD_MASK` identifiers.
- Register access depends on DC helper code outside this chunk, including MMIO read/write/update helpers and generated register-list structs in the AMD display driver.
- The macros are tied to the DCN 3.1.6 ASIC register contract. Neighboring generated headers for nearby DCN versions may look similar but are not authoritative for this ASIC.
- Hardware semantics for fields such as watermarks, VM apertures, SDPIF credits, Azalia codec verbs, and DCHUBBUB timeout/status bits are external to this header.

## Risks And Invariants

- The main invariant is exact generated-register-map fidelity. Changing a shift or mask can silently corrupt MMIO bitfield access while still compiling.
- Shift and mask pairs must stay synchronized. A mask copied from another field with a different shift can cause read/modify/write helpers to preserve the wrong bits or overwrite unrelated fields.
- Macro names are part of the API. Renaming fields, changing prefixes, or normalizing apparent oddities can break token-pasting consumers.
- Repeated register shapes are intentional. The DC perfmon 3/4/5 blocks, stream 0-15 blocks, endpoint 0-7 blocks, MCIF buffer 1-4 blocks, DWB region pairs, watermark sets A-D, VTG instances, and surface-check pairs all rely on consistent repeated naming and bit layouts.
- Some fields describe status, clear, reset, force, power, or clock-gating controls. Bad constants in these groups can cause persistent interrupts, uncleared error status, unintended reset, disabled clocks, or incorrect memory power behavior.
- The requested range is not syntactically or semantically standalone. It starts after the shift half of `DWB_OGAM_RAMA_OFFSET_B` and ends before the rest of the local-HBM/SDPIF VM-security sequence.
- Because this is a generated header, manual edits are high risk unless regenerated from the same register database and checked against the matching offset header and users.

## Unresolved Cross-Chunk References

- The beginning of the DWB OGAM RAM A field group is before this chunk, including the `DWB_OGAM_RAMA_OFFSET_B` comment and shift macro that pair with the first visible mask.
- The next chunk continues the VM/HBM/SDPIF sequence after `DCN_VM_LOCAL_HBM_ADDRESS_START`, including at least `DCN_VM_LOCAL_HBM_ADDRESS_END`, local HBM address lock control, and pipe security-level fields visible just beyond the boundary.
- The matching offsets, base indexes, and include guard are outside this chunk in the broader generated header set.
- The C code that decides when to program DWB gamma, MCIF writeback, MMHUBBUB/DCHUBBUB watermarks, Azalia audio, VM apertures, and performance monitors is outside this range.
- Hardware reset values, write-one-to-clear behavior, read-only versus writable status, and field enumerations are not encoded here; they must be resolved from hardware documentation, generated register metadata, or consuming driver code.
