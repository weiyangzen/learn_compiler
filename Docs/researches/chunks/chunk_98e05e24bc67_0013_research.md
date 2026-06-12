# Chunk Research: chunk_98e05e24bc67_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`
Line range: 29650-31186

## Scope

This chunk is the closing slice of the generated GC 9.2.1 shift/mask header. It begins in the middle of the `GC_CAC_OVRD_TD` register field definitions and ends with the file's closing `#endif`.

The range is data-only C preprocessor content. It defines hardware register bitfield shifts and masks for graphics-core blocks, including GC CAC override/weight/accumulator registers, PCC stall and throttle pattern registers, the `secacind`, `sqind`, and `didtind` address blocks, SQ wave debug/interrupt word fields, and DIDT/EDC throttle, stall, event-counter, power-limit, and threshold fields.

There are no functions, structs, enums, inline helpers, or executable C statements in this chunk. The visible public surface is 1,319 `#define` constants: 659 `__SHIFT` macros and 660 `_MASK` macros. The count differs by one because line 29650 starts after the matching `GC_CAC_OVRD_TD__OVRRD_SELECT__SHIFT` macro, which is in the previous chunk.

## APIs And Data Defined

- The API consists of preprocessor constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- These constants describe bit positions and bit masks inside 32-bit GPU registers. Consumers combine a register value with the mask and shift to extract, insert, or update individual fields.
- The chunk completes `GC_CAC_OVRD_TD` and then covers additional GC CAC override, counter, and weighting definitions for VGT, WD, BCI, UTCL2 ATCL2/router/VML2/walker, and related accumulators.
- PCC definitions describe stall patterns and first-pattern throttle reincrement/decrement selectors.
- `secacind` definitions provide `SE_CAC_CNTL`, `SE_CAC_OVR_SEL`, and `SE_CAC_OVR_VAL` fields for shader-engine CAC control and override selection/value programming.
- `sqind` definitions cover SQ debug status, wave mode/status/trap status, wave hardware ID, GPR/LDS allocation, instruction-buffer status/debug fields, wave PC/instruction/TTMP/M0/EXEC fields, and SQ interrupt word fields.
- `didtind` definitions cover repeated DIDT blocks for SQ, DB, TD, and TCP. Each block has a similar register shape: `CTRL0`, `CTRL2`, `STALL_CTRL`, `TUNING_CTRL`, `STALL_AUTO_RELEASE_CTRL`, `CTRL3`, stall patterns, MPD scale factors, throttle controls/status, weights, EDC controls, EDC stall patterns, and EDC stall delays.
- The tail adds DIDT stall event counters for SQ, DB, TD, TCP, and DBR, plus `CTRL1` min/max power fields and EDC threshold fields for SQ, DB, TD, and TCP.

## Control Flow

There is no local runtime control flow. The macros affect control flow indirectly through C code that reads, writes, or updates GPU registers:

1. A consumer includes `gc_9_2_1_sh_mask.h` and the matching offset header.
2. The consumer reads a register value with an MMIO or indirect-register helper, or prepares a value for a write.
3. The consumer uses a field's `_MASK` and `__SHIFT` macro to isolate, clear, set, or test the field.
4. The resulting register write changes hardware behavior, or the extracted value influences driver decisions and diagnostic output.

For example, DIDT control masks can enable, reset, tune, or throttle dynamic power behavior; SQ wave masks can decode wave debug state; and EDC masks can configure stall policy, stall pattern width, write permission, and per-block stall delays.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- The constants describe mutable hardware state owned by GPU registers.
- CAC definitions affect power/activity accumulation and override state for graphics-core subblocks such as VGT, WD, BCI, UTCL2 router/VML2/walker, and shader-engine CAC controls.
- SQ definitions describe debug-visible wave state: mode bits, trap status, hardware identity, allocation sizes, instruction-buffer status, program counter, instructions, temporary registers, execution masks, and interrupt-word metadata.
- DIDT definitions describe dynamic indirect-delta throttle state: control enables, resets, clock overrides, high/low power thresholds, max stall limits, stall patterns, release delays, MPD scaling, block-combination controls, EDC thresholds, and event counters.
- The final `#endif` closes the include guard opened earlier in the file; this chunk is the syntactic end of the header but not the semantic start of the file.

## Dependencies

- The matching register-address header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_offset.h`; it provides the register offsets paired with this chunk's field definitions.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_1.c` includes `gc/gc_9_2_1_sh_mask.h`, so these masks can feed GC 9.2.1 memory hub setup and register programming paths.
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_inc.h` includes `asic_reg/gc/gc_9_2_1_sh_mask.h`, making the field macros available to Vega12 power-management code.
- Power-management code in nearby generations uses the same DIDT naming pattern with `RREG32_DIDT`, `WREG32_DIDT`, and powertune tables containing register, mask, shift, and value tuples. This chunk supplies the GC 9.2.1 field contract for that style of programming.
- SQ wave field definitions are related to wave-debug consumers such as `wave_read_ind(...)` paths in `gfx_v*_*.c` and trap/CWSR assembly constants, though some assembly files carry local copies of equivalent bit positions instead of including this C header.
- Low-level access depends on AMDGPU register helpers such as `RREG32`, `WREG32`, indexed GC CAC helpers, DIDT indirect helpers, and field-update macros that understand mask/shift pairs.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A wrong shift or mask compiles cleanly but reads or writes the wrong hardware bits.
- Every field normally appears as a shift/mask pair with matching register and field names. This requested chunk starts after one member of such a pair, so line-local validation will see `GC_CAC_OVRD_TD__OVRRD_VALUE__SHIFT` without the earlier `OVRRD_SELECT` shift.
- Several fields intentionally occupy full 32-bit values, such as `ACCUMULATOR_31_0`, event counters, and EDC thresholds. Tools must not flag `0xFFFFFFFFL` masks as overbroad by default.
- Repeated DIDT SQ/DB/TD/TCP blocks use similar names with different prefixes. Copy/paste or generation drift between blocks can silently configure the wrong physical block.
- Several stall-pattern registers pack two 15-bit values into low and high halves using masks like `0x00007FFFL` and `0x7FFF0000L`; the unused top bit is intentional and should be preserved.
- Throttle pattern registers pack small fields at nibble-spaced shifts while using 3-bit masks, leaving one unused bit per nibble. A normalizer that assumes contiguous all-nibble masks would be wrong.
- The `L` suffix on mask constants is part of the generated C style. Removing or changing suffixes can alter signedness or warning behavior in macro consumers.
- The closing `#endif` is in this chunk. Any merge or regeneration that drops it breaks the whole header, not just this range.

## Unresolved Cross-Chunk References

- `GC_CAC_OVRD_TD__OVRRD_SELECT__SHIFT` and the `//GC_CAC_OVRD_TD` comment are immediately before this chunk and are needed for the complete `GC_CAC_OVRD_TD` register entry.
- Earlier chunks define the include guard, license, earlier GC register field macros, and likely the address-block sequence leading into the CAC definitions visible here.
- Field-level semantics beyond names, bit positions, and masks require the ASIC register database or programming guide; this header does not explain valid values, reset values, or side effects.
- Absolute register addresses require `gc_9_2_1_offset.h` and the corresponding MMIO/indirect access path. This chunk only defines intra-register fields.
- Runtime behavior depends on external consumers in AMDGPU graphics, power-management, wave-debug, and indirect-register access code. This chunk alone does not show which fields are programmed on GC 9.2.1 hardware.
