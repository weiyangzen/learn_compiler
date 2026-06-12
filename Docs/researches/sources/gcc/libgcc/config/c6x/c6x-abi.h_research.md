# Research: sources/gcc/libgcc/config/c6x/c6x-abi.h

## Purpose
This header remaps libgcc helper function names to the names required by the C6000 ELF ABI. It uses inline assembly aliases so generic GCC runtime helpers are exported under `__c6xabi_*` names while still resolving to the GNU-prefixed implementations.

## Important APIs/Data Structures
- Core rename macro: `RENAME_LIBRARY(GCC_NAME, AEABI_NAME)`.
- Conditional export hook: `DECLARE_LIBRARY_RENAMES`.
- Renamed helpers include division/modulo (`divi`, `divlli`, `divu`, `divull`, `divremull`, `remi`, `remlli`, `remu`, `remull`), negation/multiplication/shifts (`negll`, `mpyll`, `llshr`, `llshru`, `llshl`), and float/integer conversions (`fixdlli`, `fixdu`, `fixdull`, `fixflli`, `fixfu`, `fixfull`, `fltllid`, `fltulld`, `fltllif`, `fltullf`).
- ABI mode marker: `LIBGCC2_GNU_PREFIX`.

## Control Flow
There is no runtime flow. Preprocessor `#ifdef L_<name>` guards choose which single rename macro becomes `DECLARE_LIBRARY_RENAMES` in the current compilation context. The rename itself is implemented by inline assembler directives emitting `.globl __c6xabi_<abi-name>` and `.set __c6xabi_<abi-name>, __gnu_<gcc-name>`.

## Dependencies
- Depends on libgcc compilation units defining exactly one `L_*` selector per helper build.
- Some conversions are handled here specifically because they are excluded from soft-fp by `softfp_exclude_libgcc2`.
- Requires assembler support for `.globl` and `.set`.

## Integration Points
- Bridges generic libgcc helper implementations to the TI C6X ABI naming scheme.
- Intended for inclusion during helper builds so the right alias is emitted alongside the implementation.
- `LIBGCC2_GNU_PREFIX` signals that the underlying implementation symbols use the `__gnu_` prefix that the aliases target.

## Risks
- The file assumes one active `L_*` selector at a time; multiple matches would redefine `DECLARE_LIBRARY_RENAMES`.
- Alias-only export means the target ABI surface depends on the underlying GNU-named implementation also being present in the link.
- The split handling between this header and soft-fp exclusions creates a maintenance boundary that can drift.

## Test/Build Signals
- The `.set __c6xabi_* , __gnu_*` form is the defining build artifact.
- Distinct `L_*` guards show the file is evaluated in the same per-helper compile model as other libgcc runtime sources.
- Inclusion of conversion helpers excluded from soft-fp highlights this header’s role as a cleanup layer for ABI completeness.
