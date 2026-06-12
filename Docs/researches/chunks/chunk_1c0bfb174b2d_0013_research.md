# Chunk Research: chunk_1c0bfb174b2d_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`  
Line range: 29733-30033

## Scope

This chunk is the final slice of the generated AMD GC 9.0 register shift/mask header. It exports C preprocessor constants only: `__SHIFT` bit offsets and `_MASK` bit masks for Graphics Core MMIO register fields. There are no functions, structs, calls, branches, loops, locks, allocations, or direct register reads/writes in this line range.

The range covers the DBR portion of DIDT control and EDC registers, global DIDT stall event counters for several graphics blocks, EDC counter registers for TA/TCI/TCP/TD, and the file-closing `#endif`.

## Exported APIs and Macro Families

- `DIDT_DBR_CTRL0` through `DIDT_DBR_CTRL3` define Dynamic Inductive Droop Tuning controls for the DBR block. Visible fields include DIDT enable/reset, clock override, stall/tuning/auto-release enables, high-power threshold, auto MPD enable, stall event enable and counter clear, min/max power, max power delta, interval sizing/ratio, throttle policy, trigger throttle low bit, power-level low bit, stall pattern width, level-combine enables, stall qualification, stall selection, forced stall, and stall delay enable.
- `DIDT_DBR_STALL_CTRL`, `DIDT_DBR_TUNING_CTRL`, and `DIDT_DBR_STALL_AUTO_RELEASE_CTRL` expose stall delay limits, maximum allowed stalls, high/low max-power-delta tuning fields, and a 24-bit stall auto-release time field.
- `DIDT_DBR_STALL_PATTERN_1_2`, `_3_4`, `_5_6`, and `_7` define seven DIDT stall pattern fields. Paired registers pack two 15-bit patterns into one 32-bit word with high-bit unused fields; pattern 7 occupies the low 15 bits of its own register.
- `DIDT_DBR_WEIGHT0_3`, `DIDT_DBR_WEIGHT4_7`, and `DIDT_DBR_WEIGHT8_11` define twelve 8-bit weight fields, packed four per register.
- `DIDT_DBR_EDC_CTRL`, `DIDT_DBR_EDC_THRESHOLD`, `DIDT_DBR_EDC_STATUS`, `DIDT_DBR_EDC_STALL_DELAY_1`, `DIDT_DBR_EDC_OVERFLOW`, and `DIDT_DBR_EDC_ROLLING_POWER_DELTA` describe EDC enable/reset/clock/force-stall controls, throttle and stall-pattern selectors, write permission for power delta, GC/SE level-combine controls, a full-width EDC threshold, FSM/throttle status, DBR0/DBR1 EDC stall delays, overflow flags/counters, and full-width rolling power delta state.
- `DIDT_DBR_EDC_STALL_PATTERN_1_2`, `_3_4`, `_5_6`, and `_7` mirror the DIDT stall-pattern packing for EDC-specific stall patterns.
- `DIDT_SQ_STALL_EVENT_COUNTER`, `DIDT_DB_STALL_EVENT_COUNTER`, `DIDT_TD_STALL_EVENT_COUNTER`, `DIDT_TCP_STALL_EVENT_COUNTER`, and `DIDT_DBR_STALL_EVENT_COUNTER` define full-width stall event counter fields for SQ, DB, TD, TCP, and DBR.
- `TA_EDC_CNT`, `TCI_EDC_CNT`, `TCP_EDC_CNT_NEW`, and `TD_EDC_CNT` define small packed EDC error counters for texture/address, texture cache interface, TCP cache/LFIFO/VM/UTCL1/DB RAM paths, and texture data FIFO paths. Field names distinguish SEC, DED, and SED count types where exposed.

## Control Flow and Programming Model

This chunk has no executable control flow. The programming model is implied by the register field names:

- Driver code elsewhere combines these masks and shifts with companion register addresses to compose MMIO writes and extract MMIO read fields.
- DIDT DBR setup likely follows a configure-then-enable pattern: program power thresholds, interval sizes, stall delays, stall patterns, and weights; enable tuning, stall control, auto-release, and event counting; then assert `DIDT_CTRL_EN` or `GC_DIDT_ENABLE`.
- Reset and clear fields such as `DIDT_CTRL_RST`, `EDC_SW_RST`, and `DIDT_STALL_EVENT_COUNTER_CLEAR` imply side-effect writes. The header exposes bit placement only, not pulse width, ordering, readback, or write-one-to-clear semantics.
- Stall-event and EDC count registers imply monitoring paths: software can read full-width or packed counters, observe overflow/status fields, and clear or reset counters through control bits defined in this or nearby chunks.
- The repeated stall-pattern and weight registers imply table-like programming of throttle/stall behavior. The chunk exposes packing widths and positions but not the interpretation of pattern bits, weight scaling, power units, timing units, or legal policy values.

## State Represented

The macros describe hardware bit layout, not software-owned state. Visible hardware state categories include:

- DBR DIDT enablement, reset state, clock override state, stall control, tuning, auto-release, high-power threshold, auto MPD, and stall-event counter control.
- DBR power and interval parameters: min/max power, max power delta, short-term interval size, long-term interval ratio, and high/low tuning deltas.
- DBR stall behavior: delay values, maximum allowed stalls, auto-release time, selected throttle and power-level bit positions, stall pattern bit count, stall selector, forced stall, and stall delay enable.
- Seven DIDT stall patterns and seven EDC stall patterns, each represented as 15-bit pattern fields with explicit unused regions.
- Twelve DBR weighting fields, each 8 bits wide.
- EDC state for enable/reset/clock override, forced stall, throttle trigger, stall-pattern width, power-delta write allowance, GC/SE EDC enables or level combines, threshold, FSM state, throttle level, DBR0/DBR1 stall delay, overflow, and rolling power delta.
- Full-width DIDT stall event counters for SQ, DB, TD, TCP, and DBR.
- Packed EDC error counts for TA, TCI, TCP, and TD memories/FIFOs, including single-error-corrected, double-error-detected, and single-error-detected categories as named by the generated fields.

## Dependencies and Consumers

This header slice depends only on C preprocessor inclusion and AMD's generated ASIC register-header naming convention. It must be paired with companion GC 9.0 register address/base-index headers that define the actual MMIO offsets for the `DIDT_DBR_*`, `DIDT_*_STALL_EVENT_COUNTER`, and `*_EDC_CNT*` registers.

Expected consumers are AMDGPU GC power-management, reliability, and low-level register-access code that use register offset, mask, and shift triples to read-modify-write hardware registers. This chunk does not define enum values, reset defaults, valid ranges, units, signedness, latch timing, counter saturation behavior, interrupt behavior, or clock/power prerequisites.

## Risks

- These constants directly define MMIO bit placement. Any incorrect shift or mask can corrupt adjacent control, threshold, status, or counter fields in the same register.
- Several registers mix control bits, side-effect bits, and reserved or unused high bits. Callers must preserve unrelated fields and use hardware-specific reset/clear semantics that are not documented in this generated header.
- Full-width masks use `0xFFFFFFFFL`, and high-bit masks use `L`-suffixed constants such as `0xFFFF0000L` and `0xFF800000L`. Consumers should treat these as unsigned 32-bit MMIO fields rather than relying on signed long behavior across platforms.
- The packed EDC counters are mostly 2-bit fields. Software that aggregates counts must account for narrow field width, possible saturation or wrap behavior, and any external clear/reset mechanism not visible here.
- The field names expose SEC/DED/SED categories but not how the hardware increments, clears, or reports them. Misinterpreting these fields could produce incorrect reliability telemetry.
- Repeated DIDT and EDC stall-pattern layouts invite copy/paste or table-index mistakes, especially because paired pattern registers place the first pattern in bits 0-14 and the second in bits 16-30, leaving bit 15 and bit 31 unused.

## Unresolved Cross-Chunk References

- Earlier chunks are required to understand the preceding DIDT register families and whether DBR mirrors SQ, DB, TD, TCP, or other block-specific DIDT layouts.
- Companion GC 9.0 address/base-index headers are required to bind these masks and shifts to actual MMIO register addresses.
- Driver source outside this header is required to resolve legal values, units, sequencing, reset/clear side effects, counter lifetime, overflow handling, and power/clock gating requirements.
- The chunk ends at the file-closing `#endif`, so there are no later lines in this source file for continuation. Any remaining context must come from adjacent generated headers or consuming AMDGPU driver code.
