# Chunk Research: chunk_eef78f13ede0_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`  
Line range: `40060-40550`

## Scope

This chunk is the final slice of a generated AMD GC 12.0.0 register shift/mask header. It contains C preprocessor constants only: no functions, structs, enums, direct register accesses, branches, or loops.

The visible macro contract is the standard AMD ASIC register-field surface:

- `<REGISTER>__<FIELD>__SHIFT` gives the low bit position for a field.
- `<REGISTER>__<FIELD>_MASK` gives the bit mask used to isolate or program that field.
- Address-block comments group related register fields by generated hardware block.

The chunk starts mid-register with the tail masks for `RTAVFS_REG189`, then completes `RTAVFS_REG190` through `RTAVFS_REG194`, defines the `PACKER_CONTROL` fields, covers a large Shader Queue indexed-register block under `gfx_se_sqind`, defines two `gfx_se_secacind` CAC registers, and ends the file with `#endif`.

## APIs And Data Surface

The exported API surface is macro-only. Consumers include this header together with matching GC 12.0.0 register address/offset headers and use the masks/shifts with AMDGPU register helper macros or generated register tables.

Visible macro families:

- `RTAVFS_REG189` tail masks: voltage code, regulator-on, above-retention-voltage, and reserved fields. The matching shifts and earlier fields are outside this chunk.
- `RTAVFS_REG190`: runtime AVFS control fields for ignoring RLC requests, ripple-counter output selection, running the loop, saving/restoring CPO weights, and resetting retention registers.
- `RTAVFS_REG191`: debug stop-point controls for the RTAVFS state machine, including startup, idle, reset/start CPO/ripple-counter phases, final result ready, voltage-code ready, target-voltage ready, stop CPOs, and wait-for-ack.
- `RTAVFS_REG192` through `RTAVFS_REG194`: AVFS scaled/final minimum CPO counts, FSM state, and ripple-counter readback.
- `PACKER_CONTROL`: a 64-bit register layout with present/enable bits, stream ID, and reserved fields.
- `SQ_DEBUG_STS_LOCAL`, `SQ_DEBUG_CTRL_LOCAL`, `SQ_WAVE_ACTIVE`, and `SQ_WAVE_VALID_AND_IDLE`: local SQ debug status/control and wave-slot visibility.
- `SQ_WAVE_*` state registers: wave mode, status, private state, GPR/LDS allocation, instruction-buffer status/debug, exception flags, trap control, scratch base, hardware IDs, scheduler mode, shader cycle counters, DVGPR allocation, PC, TTMP registers, `M0`, and `EXEC`.
- `SQ_PERF_SNAPSHOT_*`: performance snapshot data and PC fields.
- `SE_CAC_ID` and `SE_CAC_CNTL`: shader-engine CAC block/signal selection and threshold fields.

## Control Flow

There is no runtime control flow in this range. The only ordering semantics are generated-file organization:

1. Address-block comments select a hardware register block.
2. Register comments introduce a register name.
3. Most registers list all `__SHIFT` macros first, followed by the matching `_MASK` macros.
4. Repeated wave-state registers use consistent one-field or packed-field patterns.
5. The final `#endif` closes the header guard opened earlier in the file.

Runtime behavior is supplied by code that includes this header and performs MMIO reads/writes through AMDGPU register helpers. For example, code may read an SQ wave status register, mask `SQ_WAVE_STATUS__VALID_MASK`, then shift by `SQ_WAVE_STATUS__VALID__SHIFT` to test whether a selected wave slot is valid. This chunk itself does not show those call sites.

## State And Register Semantics

All state described here is hardware register state, exposed indirectly by constants:

- RTAVFS fields model adaptive-voltage/frequency loop control, debug stop points, CPO counts, FSM state, and ripple-counter readback.
- `PACKER_CONTROL` appears to describe a debug/trace packing port: presence, enable, stream ID, and wide reserved upper bits.
- SQ debug status fields expose local busy state and per-subunit busy flags (`SQ`, `IS`, `IB`, `ARB`, `EXP`, `BRMSG`, and `VM`).
- Wave-state fields expose or control selected wave execution context: mode flags, trap/debug status, validity/idle state, privilege/trap state, barrier state, priorities, halt/error flags, scratch/perf/ttrace enablement, VGPR/LDS allocation, outstanding instruction-buffer counters, exception flags, trap enables, scratch base address, hardware identity, scheduler dependency mode, cycles, PC, temporary trap registers, `M0`, and execution masks.
- DVGPR allocation is split across `SQ_WAVE_DVGPR_ALLOC_LO` and `SQ_WAVE_DVGPR_ALLOC_HI`, with four 7-bit segment fields per register.
- `SQ_WAVE_TTMP0` through `SQ_WAVE_TTMP15`, `SQ_WAVE_M0`, `SQ_WAVE_EXEC_LO`, and `SQ_WAVE_EXEC_HI` are full-width data-style fields with masks of `0xFFFFFFFFL`.
- `SE_CAC_ID` packs CAC block and signal selection into low bits, while `SE_CAC_CNTL` exposes a 16-bit threshold.

The header does not identify access permissions. Some fields are named like controls, others like status/readback, and consumers must rely on hardware documentation or generated register metadata outside this `_sh_mask.h` file to know whether a field is writable.

## Dependencies

This chunk depends on the broader generated GC 12.0.0 register ecosystem:

- The file-level include guard and earlier generated context before line 40060.
- Matching register address/offset definitions, typically in paired GC 12.0.0 offset headers, because this file only defines field layouts.
- AMDGPU register helper macros and generated register tables that combine register addresses with these shift/mask names.
- RLC/AVFS management code for the `RTAVFS_REG*` fields.
- Debug, profiling, wave inspection, and trap/debug support paths for the `SQ_*` wave and performance snapshot fields.
- Hardware documentation or generator metadata for field access permissions, reset values, enumerated meanings, and per-ASIC validity.

## Risks And Maintenance Notes

- Generated-header risk: hand-editing any shift or mask can silently break register programming or debug readback. Corrections should come from the ASIC register generator or authoritative hardware metadata.
- Boundary risk: the chunk begins with masks for `RTAVFS_REG189` but not the corresponding field shifts, so that register cannot be fully validated from this slice alone.
- Width risk: `PACKER_CONTROL` uses 64-bit masks such as `0xFFFFFFFFFFFFFF00L`, while most other fields are 32-bit. Consumers and generator tooling must preserve the intended integer width.
- Signedness risk: masks with the high bit set, such as `0x80000000L`, `0xC0000000L`, `0xE0000000L`, and `0xF8000000L`, rely on the kernel's existing unsigned register-helper usage.
- Packed-field risk: many fields share a register word. A mismatched shift/mask pair can corrupt adjacent wave state, trap state, or debug counter fields.
- Status/control confusion risk: fields named `BUSY`, `IDLE`, `VALID`, `CURRENT`, exception flags, and performance snapshot values may be read-only or write-one-to-clear, but those semantics are not visible here.
- ABI naming risk: macro names are consumed mechanically. Apparent spelling quirks such as `RTAVFSSTOPATTARGETVOLATGEREADY` should not be corrected locally unless all generated headers and users are regenerated consistently.

## Unresolved Cross-Chunk References

- The start of `RTAVFS_REG189` is before line 40060; its shifts and earlier fields are needed to validate the visible tail masks.
- The file header, include guard name, generation provenance, and all earlier GC 12.0.0 register blocks are outside this chunk.
- Matching register address macros and base/index definitions are not in this `_sh_mask.h` slice.
- Access permissions, reset values, enumerated field meanings, and hardware sequencing requirements are not encoded here.
- Runtime consumers for RTAVFS, SQ wave inspection, trap/debug handling, performance snapshots, and CAC programming are outside this chunk and must be inspected separately to determine which fields are actively used.
