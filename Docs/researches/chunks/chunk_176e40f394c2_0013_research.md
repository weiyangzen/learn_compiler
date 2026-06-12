# Chunk Research: chunk_176e40f394c2_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h`  
Line range: 29700-31176

## Scope

This chunk is the tail of the generated AMD GC 9.1 shift/mask header. It exports C preprocessor constants only: `REGISTER__FIELD__SHIFT` bit offsets and `REGISTER__FIELD_MASK` bit masks for graphics-core MMIO/indirect register fields. There are no functions, structs, branches, loops, allocations, locking operations, or direct hardware accesses in this line range.

The range starts mid-register with the remaining `SQ_WAVE_HW_ID` masks, covers shader wavefront debug/state registers and SQ interrupt-word layouts, then covers the complete `addressBlock: didtind` DIDT register field definitions for SQ, DB, TD, TCP, and DBR blocks. It ends with full-width DIDT stall event counter masks and the file-level `#endif`.

## Exported APIs and Macro Families

- The API surface is entirely macro-based. Callers use token-pasting helpers such as `REG_SET_FIELD(value, REG, FIELD, field_val)` and `REG_GET_FIELD(value, REG, FIELD)` to combine these field masks and shifts with register values.
- `SQ_WAVE_HW_ID` tail masks expose hardware identity fields for a selected wave: CU, shader-array/shader-engine, thread-group, VM, queue, state, and micro-engine IDs. The corresponding shifts and lower masks are defined immediately before this chunk.
- `SQ_WAVE_GPR_ALLOC`, `SQ_WAVE_LDS_ALLOC`, `SQ_WAVE_IB_STS`, `SQ_WAVE_PC_LO/HI`, `SQ_WAVE_INST_DW0/DW1`, `SQ_WAVE_IB_DBG0/DBG1`, `SQ_WAVE_FLUSH_IB`, `SQ_WAVE_TTMP0` through `SQ_WAVE_TTMP15`, `SQ_WAVE_M0`, and `SQ_WAVE_EXEC_LO/HI` define the bit layout for selected wavefront debug and save-state registers.
- `SQ_INTERRUPT_WORD_AUTO_CTXID`, `SQ_INTERRUPT_WORD_AUTO_HI`, `SQ_INTERRUPT_WORD_AUTO_LO`, `SQ_INTERRUPT_WORD_CMN_CTXID`, `SQ_INTERRUPT_WORD_CMN_HI`, `SQ_INTERRUPT_WORD_WAVE_CTXID`, `SQ_INTERRUPT_WORD_WAVE_HI`, and `SQ_INTERRUPT_WORD_WAVE_LO` define packed SQ interrupt payload fields. They cover thread-trace events, WLT, buffer-full, timestamp and overflow flags, UTC error status, SE/SH/SIMD/CU/wave IDs, privilege and auto-restore flags, encoding fields, and interrupt data payload fragments.
- The `addressBlock: didtind` block defines DIDT field layouts for five repeated graphics sub-block families: `DIDT_SQ_*`, `DIDT_DB_*`, `DIDT_TD_*`, `DIDT_TCP_*`, and `DIDT_DBR_*`.
- Each DIDT family includes `CTRL0`, `CTRL1`, `CTRL2`, `STALL_CTRL`, `TUNING_CTRL`, `STALL_AUTO_RELEASE_CTRL`, `CTRL3`, stall pattern registers, weight registers, EDC control/threshold/stall-pattern/status/delay/overflow/rolling-power-delta registers, and a full-width stall event counter.
- DIDT control fields include enable, reset, clock override, stall/tuning/auto-release enables, high-power thresholds, auto MPD, stall event enable/clear, RLC force-stall controls, maximum stall allowance, minimum power, safe power, power accumulator shift, stall pattern selection, force stall, stall delay, and GC/SE level-combine enable fields.
- DIDT EDC fields include `EDC_EN`, `EDC_SW_RST`, clock override, force stall, trigger throttle low bit, stall pattern bit count, allow-write power-delta, GC/SE EDC enables, stall policy, EDC thresholds, throttle level/status, overflow flags/counters, and rolling power-delta values.

## Control Flow and Programming Model

This header chunk has no executable control flow. The implied programming model is register read/modify/write and field extraction in other AMDGPU, KFD, and PowerPlay code:

- Wave debug readers select a wave through SQ indirect access and read registers such as `ixSQ_WAVE_PC_LO`, `ixSQ_WAVE_EXEC_LO`, `ixSQ_WAVE_HW_ID`, `ixSQ_WAVE_GPR_ALLOC`, `ixSQ_WAVE_LDS_ALLOC`, `ixSQ_WAVE_IB_STS`, and `ixSQ_WAVE_IB_DBG0`. These masks describe how consumers can decode those raw words into wave identity, program counter, instruction, resource allocation, barrier/counter, TTMP, M0, and EXEC state.
- SQ interrupt processing reads packed context words from interrupt-ring entries and uses the `SQ_INTERRUPT_WORD_*` masks to distinguish auto, instruction, and wave encodings, then extract source identity and event bits.
- DIDT programming follows a hardware-control sequence external to this header: read a DIDT register, clear the target mask, shift and mask the new field value, write the result back through direct or indirect DIDT access, and in some paths notify the SMC about the enabled DIDT block mask.
- DIDT EDC control flows can enable or disable EDC and assert/deassert software reset by updating paired fields such as `EDC_EN` and `EDC_SW_RST`; the header supplies only bit placement, not sequencing rules.
- DIDT status and event counter fields imply polling or sampling flows for throttle state, overflow state, rolling power delta, and stall event counts. Counter-clear semantics are represented only by control field names, not by comments or helper code in this chunk.

## State Represented

The macros describe hardware state layout, not software-owned state.

- Wave state includes selected wave hardware identity, VGPR/SGPR allocation base and size, LDS allocation base and size, instruction-buffer counters, PC words, instruction words, instruction-buffer debug FSM/state bits, TTMP scratch registers, M0, and EXEC lane masks.
- SQ interrupt state includes event bits for thread trace, WLT, thread-trace buffer full, register and command timestamps, host/immediate overflow conditions, UTC errors, interrupt payload data, privilege state, wave/CU/SIMD/SE/SH identity, and payload encoding.
- DIDT SQ/DB/TD/TCP/DBR control state includes block enable/reset/clock state, power threshold and accumulator parameters, stall/tuning policy, stall auto-release timing, stall pattern selection, forced-stall state, level-combine state, and per-level weights.
- DIDT EDC state includes enable/reset/clock state, trigger and stall-pattern parameters, threshold values, FSM state, throttle level, overflow indications, overflow counters, rolling power delta, and block-specific stall delay bits.
- DIDT event counters expose full 32-bit stall-event counts for SQ, DB, TD, TCP, and DBR.

## Dependencies and Consumers

This header depends only on C preprocessor inclusion and the AMD generated register-header naming convention. It must be paired with `gc_9_1_offset.h` or equivalent generated offset headers that define `mm*` and `ix*` register addresses for the same symbolic register names.

Important visible consumers and helper patterns include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu.h` defines `REG_FIELD_SHIFT`, `REG_FIELD_MASK`, `REG_SET_FIELD`, and `REG_GET_FIELD`, which token-paste directly against the macro names defined here.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_0.c` reads many `SQ_WAVE_*` registers while capturing wave data for GC 9.x debug paths.
- `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_int_process_v9.c` uses compatible `SQ_INTERRUPT_WORD_*` field names to decode KFD SQ interrupt payloads.
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_powertune.c` uses DIDT register masks and shifts to program Vega10 DIDT configuration and EDC control registers through direct and indirect register access helpers.
- Other GC generation headers define similarly named fields with different widths or additional fields, so consumers must include the correct ASIC-generation header set for the running device.

## Risks

- The chunk starts in the middle of `SQ_WAVE_HW_ID`: line 29700 contains `CU_ID_MASK`, while the register comment, shifts, and lower masks are in the previous chunk. A merged analysis needs the earlier lines to describe the complete register.
- The chunk includes the file-level `#endif`; any source generator or merger must preserve the guard boundary and should not treat following blank lines as another register block.
- These constants directly determine MMIO bit placement. Wrong masks, shifts, or ASIC-version pairing can corrupt adjacent fields, misdecode wave debug dumps, misclassify SQ interrupts, or alter GPU power/throttling behavior.
- DIDT macros mix configuration, status, event-counter, reset, clear, overflow, and unused/reserved fields in adjacent bits. Callers must preserve unrelated bits and follow hardware-specific semantics not documented in this generated header.
- Full-width and high-bit masks use `L`-suffixed constants such as `0xFFFFFFFFL`, `0x80000000L`, and `0xFF800000L`. Downstream code should handle these as unsigned register bitfields and avoid signed-width assumptions.
- Repeated DIDT families are structurally similar but not perfectly identical. For example, EDC stall-delay coverage differs by block family in this slice, so table-driven code should not assume every SQ/DB/TD/TCP/DBR register family has the same delay registers.
- Some fields named `UNUSED` or `UNUSED_0` still have masks. They should normally be preserved or written according to hardware initialization tables rather than freely repurposed by driver code.
- Valid enumerated values, reset defaults, units for thresholds/timers, overflow clear behavior, and clock/power prerequisites are absent from this chunk and must be resolved from hardware documentation or active driver programming tables.

## Unresolved Cross-Chunk References

- Lines before 29700 are needed for the full `SQ_WAVE_HW_ID` definition and for preceding `SQ_WAVE_STATUS`/`SQ_WAVE_TRAPSTS` context used by the same wave debug readout path.
- Offset/base headers outside this chunk are required to bind these masks and shifts to actual direct or indirect register addresses such as `ixSQ_WAVE_GPR_ALLOC`, `ixDIDT_SQ_CTRL0`, and `ixDIDT_DBR_EDC_CTRL`.
- Driver code outside this header is required to resolve DIDT legal values, initialization tables, ASIC feature gating, SMC interaction, and whether particular fields are write-one-to-clear, sticky, read-only, or reserved.
- KFD interrupt decoding code must be checked alongside this generated layout because some KFD files define local SQ interrupt-word masks rather than including this exact header.
- Adjacent GC generation headers are needed before assuming compatible layouts across GC 9.1, 9.2.x, 9.4.x, 10.x, 11.x, or 12.x. Similar macro names can have different field widths and additional fields.
