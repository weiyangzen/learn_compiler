## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`

**Purpose:** Partial view of a generated AMD GPU GC 9.4.2 register bitfield mask/shift header. It defines preprocessor constants for extracting or constructing register fields, mostly `__SHIFT` and `_MASK` pairs.

**Important symbols/configuration:**  
This chunk covers many `GC_CAC_*` registers for clock/activity counter weighting, accumulators, and override controls. Accumulator fields are commonly full 32-bit values using `ACCUMULATOR_31_0_MASK 0xFFFFFFFFL`; SQ accumulators split into lower 32 bits and upper `ACCUMULATOR_39_32` masks. Weight registers usually pack two 16-bit signal weights into low/high halves, such as `*_SIG0_MASK 0x0000FFFFL` and `*_SIG1_MASK 0xFFFF0000L`.

It also defines throttle/stall pattern fields for `EDC`, `PCC`, and `PWRBRK`, including packed 15-bit stall patterns, first-pattern tables, hysteresis control, and fixed-pattern performance counters.

The visible `addressBlock` comments introduce `secacind` and `sqind`. `SE_CAC_CNTL`, `SE_CAC_OVR_SEL`, and `SE_CAC_OVR_VAL` describe shader-engine CAC controls. The `SQ_*` section defines shader queue debug, wave state, trap status, hardware IDs, GPR/LDS allocation, instruction-buffer debug, wave PC/instruction snapshots, TTMP registers, execution masks, and interrupt-word layouts.

**Dependencies:**  
No functions, types, includes, or runtime dependencies are visible. This header depends on C preprocessing only. In practice these masks are useful only alongside register address definitions and MMIO access helpers, but those are not shown in the chunk.

**Integration role:**  
This file is ABI/binary-tooling relevant because it encodes hardware register layouts. Driver code can use these constants to read, mask, shift, and write GPU register fields without hard-coding bit positions. Debuggers or register-dump tooling may also use the constants to decode SQ wave state and interrupt words.

**Risks:**  
The chunk starts mid-file, so nearby context such as include guards and earlier register groups is unavailable. The constants use `L` suffixes; consumers should avoid signed-width surprises and prefer unsigned register types when combining masks like `0xFFFFFFFFL` or high-bit masks. Field names such as `OVRRD_*` appear consistently misspelled and should not be “corrected” casually because generated names may be referenced elsewhere. Any edit to these values risks hardware misprogramming or broken register decoding.

**Study notes:**  
Patterns are regular: each register comment is followed by one or more `FIELD__SHIFT` values and matching `FIELD_MASK` values. The mask width often reveals the field size: `0x00000001L` is 1 bit, `0x0000003FL` is 6 bits, `0x000003FFL` is 10 bits, and `0x7FFF0000L` is a packed 15-bit high-half pattern. For SQ wave inspection, key decode groups are `SQ_WAVE_STATUS`, `SQ_WAVE_TRAPSTS`, `SQ_WAVE_HW_ID`, `SQ_WAVE_GPR_ALLOC`, `SQ_WAVE_IB_STS`, and the `SQ_INTERRUPT_WORD_*` layouts.
