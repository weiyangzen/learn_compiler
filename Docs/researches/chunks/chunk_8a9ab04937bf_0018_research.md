# Chunk Research: chunk_8a9ab04937bf_0018

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`
Line range: 42356-44165

## Scope

This chunk is the tail of a generated AMD GC 10.1.0 register shift/mask header. It contains only preprocessor constants and comments; there are no C functions, types, runtime branches, or executable statements. The chunk starts mid-definition for `SE_SA0WGP02TCP1_SAMPLEDELAY`, continues through additional shader-engine sample-delay masks, defines `sqind` wave debug/status bitfields, defines `didtind` dynamic current/thermal throttling bitfields for SQ/DB/TD/TCP blocks, then closes the header with `#endif`.

## APIs and Constants

The public API surface is a large set of `#define` macros following the local generated naming convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the field lsb.
- `<REGISTER>__<FIELD>_MASK` gives the field mask as a 32-bit literal with an `L` suffix.

Primary register groups in this chunk:

- `SE_*_SAMPLEDELAY`: per-shader-engine/sample-array/WGP sample delay field definitions. Each visible complete register has `SAMPLEDELAY` at shift `0x0` with mask `0x0000003F`, and `RESERVED` at shift `0x6` with mask `0xFFFFFFC0`.
- `SQ_*` under `addressBlock: sqind`: shader queue wave debug and wave state registers such as `SQ_DEBUG_STS_GLOBAL`, `SQ_DEBUG_STS_LOCAL`, `SQ_WAVE_MODE`, `SQ_WAVE_STATUS`, `SQ_WAVE_TRAPSTS`, `SQ_WAVE_HW_ID_LEGACY`, allocation/status registers, program counter/instruction registers, TTMP/data registers, and interrupt word registers.
- `DIDT_{SQ,DB,TD,TCP}_*` under `addressBlock: didtind`: repeated DIDT control, stall, tuning, MPD scale, stall-release, weight, electrical design current (EDC), threshold, delay, status, overflow, rolling power delta, and PCC performance counter masks for SQ, DB, TD, and TCP units.
- Final event counters: `DIDT_SQ_STALL_EVENT_COUNTER`, `DIDT_DB_STALL_EVENT_COUNTER`, `DIDT_TD_STALL_EVENT_COUNTER`, and `DIDT_TCP_STALL_EVENT_COUNTER`, each exposing a full-width `DIDT_STALL_EVENT_COUNTER` field.

The macros are likely consumed by AMDGPU register access helpers and field packing/extraction macros elsewhere, usually together with address headers that define the corresponding register offsets.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time structure is the preprocessor:

- Sequential `#define` constants.
- Comment anchors naming each hardware register.
- The final `#endif`, which closes a header guard or preprocessor condition opened before this chunk.

The implied usage flow is external: driver code reads or writes a register address, combines values using these masks/shifts, and preserves or ignores reserved bits according to the mask definitions.

## State and Data Model

This chunk models hardware register state as 32-bit bitfields:

- `SAMPLEDELAY` registers expose a 6-bit programmable sample delay and mark bits 6-31 as reserved.
- `SQ_WAVE_*` registers describe per-wave execution/debug state, including wave mode flags, halt/valid/trap/barrier state, trap status, wave identity fields, GPR/LDS allocation, instruction-buffer counters, program counter words, instruction words, TTMP registers, `M0`, `EXEC`, flat scratch, and XNACK masks.
- `SQ_INTERRUPT_WORD_*` registers expose interrupt/error/wave fields for shader queue interrupt reporting.
- `DIDT_*_CTRL0/1/2/3` registers encode throttling enables, max/min power thresholds, power scaling, phase and interval controls, stall pattern selection, level combination enables, and forced/delayed stall control.
- `DIDT_*_STALL_PATTERN_*` and `DIDT_*_EDC_STALL_PATTERN_*` split stall patterns across paired 15-bit fields and a final single field.
- `DIDT_*_MPD_SCALE_FACTOR` packs multiple 4-bit MPD ratio/scale levels across the full word.
- `DIDT_*_WEIGHT0_3`, `WEIGHT4_7`, and `WEIGHT8_11` pack four 8-bit weights per register.
- `DIDT_*_EDC_*` registers represent EDC enable/configuration, thresholds, timer period, throttle control, per-unit stall delays, status, overflow, rolling power delta, and PCC perf counter state.

Most DIDT layouts repeat across SQ, DB, TD, and TCP with unit-specific field suffixes for stall delay lanes. One visible asymmetry is that `DIDT_DB_EDC_STALL_DELAY_1` only covers DB0-DB1 plus unused bits, while SQ/TD/TCP expose delay groups for lanes 0-9 across three delay registers.

## Dependencies

Visible dependencies and coupling points:

- Register address definitions are not in this chunk. The mask header must be paired with GC 10.1.0 offset/address headers for actual MMIO access.
- The `addressBlock: sqind` and `addressBlock: didtind` comments indicate indexed register spaces; callers need the correct index programming path before reading or writing these registers.
- External helper macros/functions are expected to use the `*_MASK` and `*__SHIFT` constants for bitfield insertion and extraction.
- The file is generated-style hardware metadata; correctness depends on the upstream ASIC register database and must stay synchronized with matching address headers and driver logic for GC 10.1.0.

## Risks and Edge Cases

- The line range begins in the middle of `SE_SA0WGP02TCP1_SAMPLEDELAY`: its comment and `SAMPLEDELAY__SHIFT` line are outside the chunk. A merged report should avoid treating that first visible register as fully described by this chunk alone.
- The chunk ends with `#endif`; the opening guard or conditional is outside this chunk. Any parser or migration that extracts only this range must account for the unmatched closing directive.
- These macros are purely textual and untyped. Incorrect use of masks without shifting, or shifting without masking, can silently corrupt adjacent hardware fields.
- Reserved masks are explicitly defined for many sample-delay registers. Driver writes should preserve reserved bits unless hardware documentation says a full register write is safe.
- Repeated DIDT layouts invite copy/paste or generated-name mistakes. The DB delay register layout differs from SQ/TD/TCP, so code that assumes uniform lane counts across all blocks can misprogram DB EDC delay fields.
- Full-width fields such as thresholds, rolling power delta, PCC perf counters, and stall event counters have `0xFFFFFFFF` masks; callers cannot distinguish subfields using this header alone.

## Unresolved Cross-Chunk References

- The missing start of `SE_SA0WGP02TCP1_SAMPLEDELAY` is in the preceding chunk.
- Earlier shader-engine/sample-delay register families likely define the same pattern for preceding SE/SA/WGP units.
- The register address macros, block index selection code, and MMIO helpers that consume these masks are outside this chunk.
- The header guard or conditional opened before this range is outside this chunk and closed by the visible `#endif`.
