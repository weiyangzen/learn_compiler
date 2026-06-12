# Research: sources/gcc/fixincludes/tests/base/c_asm.h

## Purpose
This fixture captures the expected output of the `dec_intern_asm` fix. It verifies that Digital UNIX internal `asm` constructs in `c_asm.h` are wrapped in `#ifdef __DECC` so they only apply to DEC C, not GCC.

## Important APIs/Data Structures
- Guard macro under test: `DEC_INTERN_ASM_CHECK`.
- Added conditional wrapper:
  `#ifdef __DECC ... #endif`
- Affected content includes `float fasm { ... };` and `#pragma intrinsic( dasm )`.

## Control Flow
1. Under the test macro, the fixed snippet becomes visible.
2. The DEC-C-specific content is wrapped in `#ifdef __DECC`.
3. The trailing test marker comment remains outside the compiler guard.

## Dependencies
- Derived from `inclhack.def` rule `dec_intern_asm`.
- Depends on the vendor compiler macro `__DECC`.

## Integration Points
- Used as regression output for a compiler-keyword collision fix.
- Shows a sed-based insertion of guard lines before and after the targeted block.

## Risks
- Compiler-vendor gating must be exact; overbroad wrapping could hide needed declarations.
- The fixture captures text structure, not whether all DEC-specific constructs in the original header were fully isolated.

## Test/Build Signals
- `DEC_INTERN_ASM_CHECK` is the direct trigger.
- Presence of the `__DECC` wrapper around the block is the expected-output signature.
- Generated preamble confirms it is a fixed-header artifact.
