# Research: sources/gcc/gcc/testsuite/gcc.target/i386/shift_mask.c

## Purpose
This compile-only regression test checks that explicit masking of x86 shift counts does not survive redundantly into generated code. x86 hardware already masks variable shift counts, so extra `and` instructions are undesirable.

## Important APIs/Data Structures
There are five scalar helpers: `test_sal`, `test_sar`, `test_shr`, `test_rol`, and `test_ror`. The key source pattern is `c & 0x1f` before shifts or rotates on 32-bit values.

## Control Flow
Each function computes a shift or rotate amount using `c & 0x1f` and returns the transformed value. GCC should recognize that the mask is unnecessary for x86 variable shifts and fold it away. The final directive scans the assembly to ensure `"and"` never appears.

## Dependencies
The file is self-contained and depends on target-specific combine knowledge in the x86 backend.

## Integration Points
It guards an optimization boundary between generic C semantics and x86 instruction semantics. The rotate helpers also test that GCC can see through the intermediate local `z`.

## Risks
The scan is broad: any unrelated `and` mnemonic in emitted code would fail the test. This makes the testcase compact but somewhat fragile.

## Test/Build Signals
Success means compilation at `-O2` with no `and` instructions in the generated assembly.
