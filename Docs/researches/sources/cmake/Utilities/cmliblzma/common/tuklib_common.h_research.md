# Research: sources/cmake/Utilities/cmliblzma/common/tuklib_common.h

## Purpose
This header defines common symbol and linkage macros shared by tuklib helper modules vendored with liblzma. Its main job is to provide namespace control, C/C++ declaration wrappers, compiler-version tests, and a portable non-returning function annotation.

## Important APIs/Data Structures
- `TUKLIB_SYMBOL_PREFIX`: optional prefix applied to exported tuklib symbols.
- Token-pasting helpers: `TUKLIB_CAT_X`, `TUKLIB_CAT`.
- `TUKLIB_SYMBOL(sym)`: constructs the externally visible symbol name.
- `TUKLIB_DECLS_BEGIN` / `TUKLIB_DECLS_END`: `extern "C"` wrappers for C++ builds.
- `TUKLIB_GNUC_REQ(major, minor)`: GNU compiler version predicate.
- `tuklib_attr_noreturn`: portable noreturn annotation using C23, C11, GNU, or MSVC syntax.
- `TUKLIB_DOSLIKE`: platform classifier for DOS-like environments.

## Control Flow
This header has only preprocessor control flow:
1. It includes `tuklib_config.h` for the base configuration/types.
2. It installs default symbol-prefix and C-linkage macros if callers have not preconfigured them.
3. It selects the best available noreturn annotation based on language standard and compiler.
4. It classifies certain Windows/OS2/MSDOS targets as `TUKLIB_DOSLIKE`.

## Dependencies
- `tuklib_config.h`, which in this tree either includes `sysdefs.h` or a minimal standard-header set.
- Compiler predefined macros and `__cplusplus`.

## Integration Points
- `tuklib_cpucores.h` uses `TUKLIB_SYMBOL` and the declaration wrappers exported here.
- Any project embedding tuklib can redefine `TUKLIB_SYMBOL_PREFIX` before inclusion to avoid symbol collisions, which is the header's main integration contract.

## Risks
- Namespace remapping is only effective if all translation units use the same prefix configuration.
- The `tuklib_attr_noreturn` logic depends on evolving language-version macros, with a FIXME note around final C23 values, so future compiler changes may require updates.

## Test/Build Signals
- The main signal is clean compilation in C and C++ consumers with and without a custom `TUKLIB_SYMBOL_PREFIX`.
- Preprocessor tests can confirm that `tuklib_attr_noreturn` selects the expected spelling on modern C23, C11, GNU, and MSVC compilers.
