# Research: sources/gcc/gcc/config/arm/linux-gas.h

## Purpose
This header captures GNU as oriented ARM Linux target settings: basic preprocessor defaults, C type selections, wchar policy, and an inline cache-flush sequence used on Linux-based GNU systems.

## Important APIs/data structures
- `DEFAULT_SIGNED_CHAR`
- `SUBTARGET_CPP_SPEC`
- `SIZE_TYPE`
- `PTRDIFF_TYPE`
- `WCHAR_TYPE`
- `WCHAR_TYPE_SIZE`
- `CLEAR_INSN_CACHE`

## Control flow
There is no runtime algorithm beyond the inline cache-flush macro. The file:
- forces unsigned `char` by default
- defines pthread/posix preprocessor additions
- selects `size_t`, `ptrdiff_t`, and `wchar_t` spellings according to whether the target is AAPCS-based
- emits an inline `swi 0x9f0002` system call sequence to flush the instruction cache

## Dependencies
- Depends on ARM target predicates such as `TARGET_AAPCS_BASED`.
- Assumes Linux syscall ABI conventions for registers `a1`, `a2`, and `a3`.
- Fits into a larger Linux target header stack that supplies linking and ABI policy.

## Integration points
- Affects front-end predefined macros and type layouts visible to user code.
- Supplies a target-specific cache maintenance primitive that back-end or runtime code can invoke through the macro.

## Risks
- Inline syscall sequences are architecture- and kernel-convention-sensitive.
- Type macro changes here would affect ABI-visible C and C++ layout decisions.
- The split between this header and other Linux ARM headers means include order matters.

## Test/build signals
- Preprocessor/type tests should validate `char`, `size_t`, `ptrdiff_t`, and `wchar_t` decisions.
- Assembly inspection or runtime tests can verify the generated cache-flush sequence.
