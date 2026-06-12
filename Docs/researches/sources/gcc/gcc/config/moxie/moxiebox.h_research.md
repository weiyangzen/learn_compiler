# Research: sources/gcc/gcc/config/moxie/moxiebox.h

## Purpose
Specializes the generic Moxie target for the `moxiebox` environment by replacing OS builtins, linker/library specs, assembler endianness policy, and a few libc-related type defaults.

## Important APIs/data structures
- `TARGET_OS_CPP_BUILTINS()` emits `moxie`, `__moxiebox__`, and `system=moxiebox`.
- `LIB_SPEC` injects a default linker script (`moxiebox.ld`) and links `-lsandboxrt -lc -lgcc` inside a start/end group when `-nostdlib` is absent.
- `LINK_SPEC` forces little-endian static linking with `-EL -Bstatic`.
- `ASM_SPEC`, `CC1_SPEC`, `CC1PLUS_SPEC` pin little-endian code generation and reject `-meb`.
- `TARGET_MOXIEBOX` acts as a compile-time marker for backend code.

## Control flow
- During preprocessing, `TARGET_OS_CPP_BUILTINS()` brands the translation unit for moxiebox-specific conditional compilation.
- During option processing, `CC1_SPEC` forces `-mel`; if `-meb` is supplied, cc1 emits an error text instead of silently accepting conflicting endianness.
- During linking, the spec injects `moxiebox.ld` unless the user already provided `-T`, then links the sandbox runtime and core libraries statically.

## Dependencies
- Depends on the base Moxie target definitions from `moxie.h`; this file overrides only selected macros.
- Assumes the presence of `moxiebox.ld` and `libsandboxrt`.
- Uses GCC driver spec machinery for `CC1_SPEC`, `CC1PLUS_SPEC`, and linker grouping.

## Integration points
- Included as an OS-specific overlay in GCC target configuration for the moxiebox tuple.
- Coordinates compiler, assembler, and linker defaults so the full toolchain stays little-endian and statically linked.
- Unsets size and wide-character type macros, implying later headers or defaults reestablish the final definitions.

## Risks
- The platform is rigidly little-endian and static-only; users passing incompatible options get immediate failures or silently lose flexibility.
- The reportable type macros are explicitly undefined here, so integration depends on include order being correct.
- Linking depends on a custom linker script and runtime library being installed under expected names.

## Test/build signals
- Compile-time signal: `-meb` should trigger the cc1 error path.
- Preprocessor signal: `__moxiebox__` and `system=moxiebox` should be visible.
- Link-time signal: binaries should pick `moxiebox.ld` by default and resolve against `sandboxrt`, `libc`, and `libgcc`.
