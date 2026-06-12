# Research: sources/gcc/libgcc/config/avr/libf7/libf7-constdef.h

## Purpose
This include file turns the declarative entries in `libf7-const.def` into actual constant object definitions. It abstracts over the AVR memory model so named LIBF7 constants are emitted either into program memory or ordinary data space.

## Important APIs/Data Structures
- Local fallback for `STATIC`.
- `USE_LPM` branch:
  - Emits `STATIC const __attribute__((__progmem__)) f7_t F7_(const_<NAME>_P)`.
- Non-`USE_LPM` branch:
  - Emits `STATIC const f7_t F7_(const_<NAME>)`.
- Both branches populate `.flags`, `.mant`, and `.expo` fields from `F7_CONST_DEF(...)`.

## Control Flow
At inclusion time the file checks `USE_LPM`. In program-memory mode it maps every active `F7_CONST_DEF` entry to a `_P` suffixed `progmem` object. Otherwise it emits ordinary `const` objects without the suffix. After replaying `libf7-const.def`, it undefines both `F7_CONST_DEF` and `STATIC` to avoid leaking state back to the includer.

## Dependencies
- Depends on `USE_LPM`, `f7_t`, and `F7_()` from the surrounding include environment, usually `libf7.c` or `libf7.h`.
- Consumes `libf7-const.def` as the actual constant inventory.
- Uses the target-dependent memory-placement policy established by `asm-defs.h`.

## Integration Points
- `libf7.c` includes this file repeatedly under various `F7MOD_const_*` guards to emit per-constant modules.
- `libf7.h` declares matching externs using the same `USE_LPM` split, so this file and the header must remain synchronized.
- Its `_P` naming convention matches helper accessors like `f7_copy_P`.

## Risks
- The `USE_LPM` split changes both storage class and symbol name, so header declarations and call sites must use the same branch.
- Because the include depends on outer macro state, accidental inclusion without the right definitions produces malformed or wrongly named objects.
- Program-memory attributes are target-specific; misuse would fail only on certain AVR families or at runtime when reading constants.

## Test/Build Signals
- The entire file exists to be re-included, so successful repeated inclusion without macro leakage is a core build signal.
- The suffix difference between `const_<NAME>` and `const_<NAME>_P` is the clearest observable sign of the chosen memory model.
- Its compactness and single responsibility make link success against `libf7.h` declarations the primary validation path.
