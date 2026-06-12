# Research: sources/gcc/gcc/config/pa/pa64-regs.h

## Purpose
This file defines the hard-register model for 64-bit PA-RISC. Compared with PA32, it collapses floating-point half-register exposure, reduces the pseudo-register count, and adjusts calling/allocator policy to the wide ABI.

## Important APIs/Data Structures
- `FIRST_PSEUDO_REGISTER = 62`.
- Register maps: `FIXED_REGISTERS`, `CALL_USED_REGISTERS`, `REG_ALLOC_ORDER`.
- Mode checks: `PA_HARD_REGNO_NREGS`, `VALID_FP_MODE_P`, `PA_HARD_REGNO_MODE_OK`.
- Debug mappings: `DEBUGGER_REGNO`, `DWARF_FRAME_REGNUM`.
- `enum reg_class` parallel to PA32, but with no meaningful `FPUPPER_REGS` content in class bitmaps.
- `FUNCTION_ARG_REGNO_P`, `REGISTER_NAMES`, `ADDITIONAL_REGISTER_NAMES`, `FP_*` range constants.

## Control Flow
- Register allocation and reload consult the fixed/call-used/alloc-order tables.
- Mode admissibility is simpler than PA32: general and FP registers both conceptually hold 64 bits, with alignment restrictions for 128-bit modes.
- Debugger numbering maps FP registers sparsely into their HP numbering scheme while DWARF uses identity mapping.

## Dependencies
- Consumed by generic PA backend logic in `pa.h`.
- Depends on `TARGET_SOFT_FLOAT`, `UNITS_PER_WORD`, and register predicates defined around the PA target.

## Integration Points
- Defines the allocator-visible ABI for PA64.
- Determines argument-register eligibility for both integer and FP arguments.
- Feeds assembler output and debugger/unwind register numbering.

## Risks
- The deliberate loss of FP half-addressability is a GCC limitation workaround; changes here could ripple into machine descriptions and spill logic.
- Alignment restrictions for wide modes are essential for correctness.
- Register numbering differences vs PA32 make mixed assumptions particularly dangerous.

## Test/Build Signals
- PA64 reload/regalloc and call ABI tests are the primary checks.
- Debug/unwind validation should confirm the debugger and DWARF mappings.
- FP argument and return-value assembly tests exercise the important register ranges.
