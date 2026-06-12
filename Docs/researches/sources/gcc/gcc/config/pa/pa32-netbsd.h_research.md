# Research: sources/gcc/gcc/config/pa/pa32-netbsd.h

## Purpose
This small overlay switches the PA target to 32-bit ELF for NetBSD and supplies the constructor-list workaround needed for function-pointer canonicalization during crt initialization.

## Important APIs/Data Structures
- `TARGET_ELF32 = 1`.
- `CTOR_LIST_BEGIN`: emits an assembler reference to `__canonicalize_funcptr_for_compare` and initializes `__CTOR_LIST__`.

## Control Flow
- The file disables generic SOM assumptions by forcing ELF32 mode.
- During crtbegin construction, `CTOR_LIST_BEGIN` injects the needed symbol reference before creating the constructor list sentinel.

## Dependencies
- Inherits almost all behavior from `pa.h` and surrounding NetBSD target fragments.
- Relies on crt support machinery and the helper symbol `__canonicalize_funcptr_for_compare`.

## Integration Points
- Affects only startup object generation and the PA32 NetBSD ABI mode selection.
- Ensures function-pointer comparison support is available even in objects that would not otherwise reference the helper.

## Risks
- Extremely narrow file, but if the canonicalization reference disappears, crtend/crtbegin link resolution can fail.
- Because it only overrides a tiny part of the target, drift in shared crt conventions could silently break it.

## Test/Build Signals
- NetBSD PA crt object generation and successful links of binaries without explicit function-pointer comparisons are the main signals.
- ELF32 configuration and assembly inspection of `__CTOR_LIST__` setup provide quick validation.
