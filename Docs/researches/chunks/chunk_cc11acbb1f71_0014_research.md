# Chunk Research: chunk_cc11acbb1f71_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`
Line range: 31961-33003

## Scope

This chunk is the closing slice of a generated AMD GC 9.4.2 register shift/mask header. It contains preprocessor constants only: `#define` symbols for register field bit shifts and masks, register comments, two visible address-block comments, and the file-closing `#endif`. There are no C functions, structs, storage objects, runtime branches, loops, or direct MMIO operations in this range.

The visible API surface is the generated macro namespace consumed by AMDGPU GC 9.4.2 code through `REG_GET_FIELD`, `REG_SET_FIELD`, and related register helper conventions. In this tree, `gc_9_4_2_sh_mask.h` is included by `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_2.c` and `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_aldebaran.c`, alongside the matching `gc_9_4_2_offset.h`.

This range contains 818 `#define` lines, 216 comment lines, and 8 blank lines. It starts inside the `GC_CAC_ACC_SPI1` register definition because the register comment is immediately before the requested range, and it ends at the header guard terminator.

## APIs And Register Blocks

### GC CAC Accumulators, Weights, And Overrides

Lines 31961-32458 finish a large `GC_CAC_*` macro area for graphics core CAC accounting and override registers.

The accumulator registers expose full-width or split-width count/value fields:

- `GC_CAC_ACC_SPI1` through `GC_CAC_ACC_SPI5`: full 32-bit `ACCUMULATOR_31_0` fields for SPI accumulators.
- `GC_CAC_ACC_EA0` through `EA5`, `GC_CAC_ACC_RMI0`, `GC_CAC_ACC_UTCL2_ATCL20` through `ATCL24`: full 32-bit accumulator fields.
- `GC_CAC_ACC_SQ0_LOWER` through `SQ8_LOWER` and `GC_CAC_ACC_SQ0_UPPER` through `SQ8_UPPER`: lower registers expose `ACCUMULATOR_31_0`; upper registers expose `ACCUMULATOR_39_32`, so consumers must combine two registers for 40-bit SQ accumulator values.
- `GC_CAC_ACC_SX0`, `SXRB0`, `SXRB1`, `TA0`, `TCC0` through `TCC4`, `TCP0` through `TCP4`, `TD0` through `TD5`, `VGT0` through `VGT2`, `WD0`, `CU0` through `CU13`, `BCI1`, `UTCL2_ROUTER0` through `ROUTER9`, `UTCL2_VML20` through `VML24`, and `UTCL2_WALKER0` through `WALKER4`: full 32-bit accumulator fields.

The weight registers expose packed 16-bit signal weights:

- `GC_CAC_WEIGHT_UTCL2_ATCL2_0` and `_1` each hold two 16-bit signal weights, and `_2` holds one visible 16-bit signal weight.
- `GC_CAC_WEIGHT_EA_0` through `_2` hold EA signal weights in low/high 16-bit halves.
- `GC_CAC_WEIGHT_RMI_0` holds one 16-bit RMI signal weight.
- `GC_CAC_WEIGHT_UTCL2_ROUTER_0` through `_4` hold router signal weights `SIG0` through `SIG9` in low/high 16-bit halves.
- `GC_CAC_WEIGHT_UTCL2_VML2_0` through `_2` hold VML2 signal weights `SIG0` through `SIG4`.
- `GC_CAC_WEIGHT_UTCL2_WALKER_0` through `_2` hold walker signal weights `SIG0` through `SIG4`.

The override registers follow a repeated `OVRRD_SELECT` plus `OVRRD_VALUE` layout, with field widths varying by block size:

- Narrow one-bit selectors: `RMI`, `IA`, `PC`, `SC`, `CU`, `SX`, `SXRB`, `TA`, and `WD`.
- Two-to-six-bit selector groups: `BCI`, `CB`, `CP`, `DB`, `GDS`, `LDS`, `PA`, `SPI`, `TCC`, `TCP`, `TD`, `VGT`, `EA`, `UTCL2_ATCL2`, `UTCL2_VML2`, and `UTCL2_WALKER`.
- Wide selector groups: `GC_CAC_OVRD_SQ` uses a 9-bit select/value pair, and `GC_CAC_OVRD_UTCL2_ROUTER` uses a 10-bit select/value pair.

### Stall, Throttle, Power-Break, And Fixed-Pattern Counters

Lines 32459-32618 define masks for stall/throttle pattern registers and fixed-pattern performance counters:

- `EDC_STALL_PATTERN_1_2`, `_3_4`, `_5_6`, and `_7`: 15-bit EDC stall pattern fields packed two per register except the final single-pattern register.
- `PCC_STALL_PATTERN_1_2`, `_3_4`, `_5_6`, and `_7`: same 15-bit packed pattern structure for PCC stall patterns.
- `PCC_THROT_REINCR_FIRST_PATN_1_8`, `_9_16`, and `_17_20`: 3-bit reincrement first-pattern selectors packed at four-bit spacing, covering patterns 1-20.
- `PCC_THROT_DECR_FIRST_PATN_1_4` and `_5_7`: 5-bit decrement first-pattern selectors packed at byte spacing, covering patterns 1-7.
- `PWRBRK_STALL_PATTERN_CTRL`: power-break step interval, begin step, end step, and throttle-pattern bit-count fields.
- `PWRBRK_STALL_PATTERN_1_2`, `_3_4`, `_5_6`, and `_7`: 15-bit power-break stall pattern fields.
- `PCC_PWRBRK_HYSTERESIS_CTRL`: 8-bit maximum hysteresis.
- `FIXED_PATTERN_PERF_COUNTER_CTRL`: fixed-pattern perf counter enable and log index fields.
- `FIXED_PATTERN_PERF_COUNTER_1` through `_10`: 17-bit counter value fields.

These are compile-time field descriptions for power/throttle/stall monitoring and do not encode the policy that selects pattern values.

### `secacind` Address Block

Lines 32623-32638 introduce `addressBlock: secacind` and define three SE CAC indirect registers:

- `SE_CAC_CNTL`: `CAC_FORCE_DISABLE`, `CAC_THRESHOLD`, `CAC_BLOCK_ID`, and `CAC_SIGNAL_ID`.
- `SE_CAC_OVR_SEL`: full-width override select value.
- `SE_CAC_OVR_VAL`: full-width override value.

This block is a compact control surface for selecting a CAC block/signal, configuring a threshold, forcing CAC disable, and applying full-width override select/value data.

### `sqind` Address Block And Wave Debug Registers

Lines 32641-32906 introduce `addressBlock: sqind` and define SQ indirect wave/debug register fields:

- `SQ_DEBUG_STS_LOCAL`: local busy bit and wave-level field.
- `SQ_DEBUG_CTRL_LOCAL`: low unused byte plus two performance-selection bits for non-wave VALU MFMA and VALU MFMA MOPS instruction counting.
- `SQ_WAVE_VALID_AND_IDLE`: full-width wave-slot bitmap.
- `SQ_WAVE_MODE`: floating-point round/denorm mode fields, clamp/IEEE/LOD flags, exception-enable field, FP16 overflow flag, POPS packer bits, performance disable, GPR index enable, vector skip, and CSP field.
- `SQ_WAVE_STATUS`: SCC, SPI/user priority, privilege/trap/thread-trace/export readiness, EXEC/VCC zero flags, threadgroup/barrier/halt/trap state, valid/ECC/perf/replay/fatal halt, and must-export bits.
- `SQ_WAVE_TRAPSTS`: exception, save-context, illegal-instruction, high exception bits, exception cycle, XNACK error, and DP rate fields.
- `SQ_WAVE_HW_ID`: wave, SIMD, pipe, CU, shader-array/shader-engine, threadgroup, VM, queue, state, and ME identifiers.
- `SQ_WAVE_GPR_ALLOC`: VGPR base/size, accumulator-vector offset, SGPR base, and SGPR size fields.
- `SQ_WAVE_LDS_ALLOC`: LDS base and size fields.
- `SQ_WAVE_IB_STS`: VM/export/LGKM/VALU counters, first replay, replay count, and high VM count bits.
- `SQ_WAVE_PC_LO` and `SQ_WAVE_PC_HI`: low 32 bits and high 16 bits of the wave PC.
- `SQ_WAVE_INST_DW0` and `SQ_WAVE_INST_DW1`: full-width instruction dwords.
- `SQ_WAVE_IB_DBG0` and `SQ_WAVE_IB_DBG1`: instruction-buffer state, PC validity, prefetch counters, buffer pointers, instruction-stream/ECC/hybrid/kill state, XNACK flags, TA reset need, and queue/replay/misc counters.
- `SQ_WAVE_FLUSH_IB`: full-width unused field, likely used as a write target for an instruction-buffer flush side effect.
- `SQ_WAVE_TTMP0`, `TTMP1`, `TTMP3` through `TTMP15`: full-width trap temporary data registers. `TTMP2` is not visible in this chunk.
- `SQ_WAVE_M0`, `SQ_WAVE_EXEC_LO`, and `SQ_WAVE_EXEC_HI`: full-width M0 and EXEC mask halves.

These names expose the bit layout for wave inspection, debug state, trap status, register allocation, program counter capture, and active-lane state.

### SQ Interrupt Word Layouts

Lines 32907-33000 define packed SQ interrupt word formats:

- `SQ_INTERRUPT_WORD_AUTO_CTXID`, `_AUTO_HI`, and `_AUTO_LO`: thread-trace, WLT, buffer-full, timestamp, host overflow, immediate overflow, UTC error, SE ID, and encoding fields split between combined context-ID and hi/lo layouts.
- `SQ_INTERRUPT_WORD_CMN_CTXID` and `_CMN_HI`: common SE ID and encoding fields.
- `SQ_INTERRUPT_WORD_WAVE_CTXID`, `_WAVE_HI`, and `_WAVE_LO`: interrupt data payload, shader hardware identity, privilege bit, wave/SIMD/CU/VM/SE IDs, and encoding fields.

These layouts match the general KFD interrupt parsing model for GFX9-era SQ interrupt context words, although `amdkfd/kfd_int_process_v9.c` carries local copies of several of these definitions rather than including this generated header directly.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is created by code that includes this header, combines these field constants with matching register offsets, and invokes AMDGPU register helper macros for reads, writes, updates, and field extraction.

The implicit hardware flows represented by field names include:

- CAC monitoring flow: select CAC block/signals, program weights and overrides, read accumulator values, and combine split lower/upper SQ accumulator fields where needed.
- Throttle and power-break flow: program stall patterns, first-pattern selectors, step intervals, hysteresis, and fixed-pattern perf counter logging.
- SE CAC indirect flow: select an SE CAC target block/signal, apply threshold/disable controls, and program override select/value registers.
- SQ wave debug flow: inspect wave occupancy, mode/status/trap state, hardware identity, register allocation, LDS allocation, outstanding counters, PC, current instruction dwords, instruction-buffer debug state, trap temporaries, M0, and EXEC state.
- SQ interrupt decode flow: classify interrupt encoding and extract data, privilege, wave/SIMD/CU/SE, VM, and timestamp/overflow/thread-trace status from packed context words.

Ordering requirements, polling loops, read side effects, write-one-to-clear behavior, indirect-register index setup, and hardware sequencing are not encoded here.

## State

All symbols in this chunk are immutable compile-time constants. The runtime state represented by those constants includes:

- Counter state: CAC accumulators, fixed-pattern perf counters, SQ outstanding wait counters, replay counters, and instruction-buffer debug counters.
- Configuration state: CAC weights, CAC override selectors/values, stall/throttle/power-break patterns, hysteresis, SE CAC threshold/target selection, SQ wave mode fields, and debug-control selection bits.
- Live status state: local SQ busy/wave level, wave valid/idle slots, wave status/trap status, hardware IDs, instruction-buffer state, ECC state, XNACK state, PC validity, interrupt send context, and overflow/error flags.
- Data windows: 40-bit SQ accumulator halves, wave PC, instruction dwords, TTMP registers, M0, EXEC halves, full-width override values, and interrupt data payload fields.

The macros are untyped preprocessor constants with `L`-suffixed masks. Consumers must pair each `*_SHIFT` and `*_MASK` with the correct register name, address block, and ASIC generation.

## Dependencies

- Depends on matching GC 9.4.2 offset definitions in `gc/gc_9_4_2_offset.h` for register addresses and indirect-register indexes.
- Depends on AMDGPU register helper conventions that token-paste register and field names into `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros.
- Depends on `gfx_v9_4_2.c` and `amdgpu_amdkfd_aldebaran.c` for actual GC 9.4.2 programming, queue/debug behavior, and interrupt integration.
- Depends on lower-level MMIO/indirect access helpers to select the correct address block, especially for the visible `secacind` and `sqind` regions.
- Depends on generated AMD ASIC register specifications. The repeated accumulator, weight, override, and pattern families should be regenerated from source data rather than manually edited.

## Risks

- The chunk starts mid-register: the `//GC_CAC_ACC_SPI1` comment is outside the requested range, so a per-file merge must reconnect the boundary before treating `GC_CAC_ACC_SPI1` as incomplete or orphaned.
- Split values require careful handling. SQ CAC accumulator registers expose lower 32 bits and upper 8 bits separately; consumers that read only one half or combine without a stable read protocol can report incorrect 40-bit values.
- Many related registers differ only by numeric suffix. Copy/paste or generation errors in `CU0`-`CU13`, `SQ0`-`SQ8`, `UTCL2_ROUTER0`-`9`, and repeated stall-pattern registers would compile normally but misaddress one hardware lane/block.
- Packed fields leave unused gaps. For example PCC reincrement fields are 3-bit values spaced every 4 bits, and decrement fields are 5-bit values spaced every 8 bits; ad hoc packing code can accidentally write reserved bits.
- High-bit and full-width masks such as `0x80000000L`, `0xE0000000L`, and `0xFFFFFFFFL` should be handled with unsigned register arithmetic to avoid sign-extension or truncation bugs.
- Fields named `UNUSED`, `OVRRD_*`, `FLUSH`, `ACK`, `ERROR`, or `KILL` can have side effects or reserved-bit requirements not visible in this header.
- `TTMP2` is absent from the visible TTMP sequence. That may be intentional hardware layout or a definition located outside this chunk, but code assuming a dense TTMP0-15 macro set should verify against the full file.
- KFD interrupt code duplicates some SQ interrupt word definitions locally. Divergence between generated masks here and local copies in interrupt-processing code would be hard to catch at compile time.

## Unresolved Cross-Chunk References

- The immediately preceding chunk contains the start of `GC_CAC_ACC_SPI1` and earlier CAC accumulator families such as `GDS`, `IA`, `LDS`, `PA`, `PC`, `SC`, and `SPI0`.
- The full context for the larger `GC_CAC_*` block, including its address-block comment and any initial control registers, is outside this chunk.
- Matching register offsets for every macro in this range live outside this file in `gc_9_4_2_offset.h`.
- Actual consumers and sequencing for CAC, SE CAC indirect access, SQ wave debug reads, and interrupt handling are outside this generated header.
- The file ends in this chunk, so no later register definitions are omitted after line 33003.
