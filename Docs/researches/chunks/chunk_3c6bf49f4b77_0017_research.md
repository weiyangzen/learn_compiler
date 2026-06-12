# Chunk Research: chunk_3c6bf49f4b77_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`
Line range: 40160-41664

## Scope

This chunk is the final slice of the generated GFX11/GC 11.0.0 shift-and-mask header. It starts at the tail of `HW_LUT_UPDATE_STATUS`, defines the small `secacind` CAC block, the large `grtavfsind` RTAVFS block, the final `sqind` shader-queue wave/debug block, and closes the header with the file-level `#endif`.

The range is data-only C preprocessor content. It contains no structs, enums, functions, inline helpers, or executable statements. Its public surface is register-field metadata: `__SHIFT` macros identify bit positions and `_MASK` macros identify the corresponding field masks for use with GC register-access helpers and generated register tables.

## APIs And Data Defined

- The chunk contains 1,239 `#define` directives: 618 shift macros and 621 mask macros. The mask count is higher because the first three lines are trailing `HW_LUT_UPDATE_STATUS__UPDATE_TABLE_5_*_MASK` definitions whose matching shifts are in the prior chunk.
- The inherited `HW_LUT_UPDATE_STATUS` tail provides masks for update-table-5 done/error/error-step status bits.
- `secacind` defines `SE_CAC_ID` fields for CAC block/signal selection and `SE_CAC_CNTL` for a 16-bit CAC threshold.
- `grtavfsind` defines `RTAVFS_REG0` through `RTAVFS_REG194`, covering real-time AVFS zone timing, enable bitmaps, voltage/frequency tables, gain/divider controls, PI-loop controls, PSM measurement controls, CPO start/stop windows, CPO enable bitmaps, CPO average dividers, zone-in-use/error status, per-CPO ripple counters, frequency-count overrides, voltage-code status, loop-control/debug stop points, scaled/final CPO results, FSM state, and ripple-count readback.
- The RTAVFS block has several regular generated arrays. `RTAVFS_REG0`-`REG4` provide zone start/stop counters; `REG5`-`REG14` provide two 32-bit enable masks per zone; `REG20`-`REG24` provide per-zone CPO average dividers; `REG54`-`REG117` provide start/stop windows for CPO0-CPO63; `REG122`-`REG185` provide readback ripple counters for CPO0-CPO63.
- `sqind` defines shader queue wave/debug field masks: local busy/debug status, wave active/valid bitmaps, wave mode and status words, trap status, VGPR/LDS allocation, instruction-buffer counters, wave PC, scratch pointers, hardware IDs, POPS packer state, scheduler mode, instruction-buffer status 2, shader-cycle counter, TTMP registers, `M0`, and `EXEC` low/high masks.
- The final `#endif` closes the include guard opened at the top of the file, outside this chunk.

## Control Flow

There is no runtime control flow in this chunk. Consumers include this header together with the matching `gc_11_0_0_offset.h` and use token-pasted macro names to extract or update individual register fields.

Typical consuming flow:

1. GC/GFX/KFD code includes `gc_11_0_0_offset.h` and `gc_11_0_0_sh_mask.h`.
2. A register helper reads a 32-bit MMIO or indexed register value using an offset macro from the companion offset header.
3. The helper applies a field mask and shift from this header to test, extract, clear, or insert a bitfield.
4. The resulting value drives hardware programming, debug capture, scheduler state inspection, trap handling, or power/voltage management behavior.

The chunk therefore affects control flow indirectly. Incorrect bit positions or masks can make later code branch on the wrong busy/status bit, program the wrong RTAVFS control field, misread wave allocation/status state, or write reserved bits.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware register layout and become compile-time data for MMIO field manipulation.
- Hardware state reached through consumers includes RTAVFS voltage/frequency control state, CPO/ripple-counter measurement state, CAC thresholding, SQ wave status/trap/debug state, wave resource allocation metadata, hardware queue/pipe/VM identifiers, scratch/TTMP debug registers, and `EXEC`/`M0` wave context registers.
- Many RTAVFS fields are stateful hardware controls or counters. The same generated pattern distinguishes control bits such as enable/override/run-loop flags from readback fields such as ripple counts, FSM state, voltage-code status, and wave debug status.
- Reserved masks are part of the state contract. Consumers must preserve or avoid reserved fields when doing read-modify-write updates.

## Dependencies

- Direct include users visible in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c`, `amdgpu_amdkfd_gfx_v11.c`, `mes_v11_0.c`, `imu_v11_0.c`, `soc21.c`, `gfxhub_v3_0.c`, `sdma_v6_0.c`, `amdgpu_display.c`, `display/amdgpu_dm/amdgpu_dm_plane.c`, and KFD queue/MQD managers.
- The companion offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h`; it supplies the register addresses or indexed-register IDs for the field definitions in this file.
- Some consumers also include `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_default.h` for reset/default values.
- Register access depends on AMDGPU/KFD helper infrastructure such as MMIO read/write helpers, indexed-register helpers, and generated `REG_GET_FIELD`/`REG_SET_FIELD`-style macros that combine `reg__field_MASK` and `reg__field__SHIFT`.
- Closely related generated GC headers for other ASIC revisions provide comparison points, but this file is the specific GC 11.0.0 field-layout contract.

## Risks And Invariants

- Numeric fidelity is the central invariant. A one-bit error in a mask or shift can compile cleanly while corrupting register programming or debug interpretation.
- Shift and mask macros must remain paired by exact generated names. Token-pasting helpers depend on the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` spelling.
- This chunk begins in the middle of the `HW_LUT_UPDATE_STATUS` register group. The matching table-5 shift macros are outside this line range, so chunk-local pair checks must treat the first three masks as expected cross-chunk continuations.
- The RTAVFS block is highly repetitive. Copy/paste or generator mistakes in the CPO index embedded in `RTAVFSCPO<n>_*` names can silently point code at the wrong oscillator/counter field even when the masks look regular.
- Several fields intentionally span the full 32-bit word, such as enable bitmaps, TTMP data, scratch data, `M0`, and `EXEC` halves. Width-based linting must not treat every `0xFFFFFFFFL` mask as suspicious.
- Reserved fields are explicitly represented and sometimes occupy most of the word. Consumers should avoid writing arbitrary values into those bits unless the hardware programming sequence documents it.
- The `sqind` wave fields are debug/context-sensitive. Misinterpreting `SQ_WAVE_STATUS`, trap status, allocation fields, or hardware IDs can affect hang dumps, preemption/context-save diagnostics, and KFD debugging.
- The header closes at line 41664. Any generated edit that drops or duplicates this closing `#endif` can break all translation units that include the GC 11.0.0 generated register headers.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of `HW_LUT_UPDATE_STATUS`, including the missing shifts for the table-5 masks visible at lines 40160-40162.
- The include guard opening, license, and earlier GC register blocks are outside this chunk.
- Absolute register addresses and indexed-register IDs are not present here; they require `gc_11_0_0_offset.h`.
- Reset/default values for relevant fields, when available, require `gc_11_0_0_default.h`.
- Runtime semantics require the consumer code paths in GFX11, MES, KFD, SDMA, GFXHUB, display, and SOC setup files. This chunk only defines field positions and masks.
- The hardware register database or generator that explains RTAVFS register numbering, reserved-bit policy, and ASIC-specific differences is not visible in this source range.
