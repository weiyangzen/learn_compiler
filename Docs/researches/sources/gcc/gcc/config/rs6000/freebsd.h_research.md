# Research: sources/gcc/gcc/config/rs6000/freebsd.h

## Purpose
This header provides the base RS/6000 PowerPC FreeBSD target overlay for ELF builds. It overrides generic GNU userland defaults with FreeBSD-specific preprocessor, startup-file, linker, ABI-type, relocation, and debugging settings.

## Important APIs/Data Structures
- Driver spec macros such as `CPP_OS_DEFAULT_SPEC`, `STARTFILE_DEFAULT_SPEC`, `ENDFILE_DEFAULT_SPEC`, `LIB_DEFAULT_SPEC`, `LINK_START_DEFAULT_SPEC`, and `LINK_OS_DEFAULT_SPEC` redirect the driver to FreeBSD spec fragments.
- `LINK_SHLIB_SPEC` rewrites the shared/static linker switch behavior for the FreeBSD toolchain.
- ABI-visible type macros `SIZE_TYPE`, `WCHAR_TYPE`, and `WCHAR_TYPE_SIZE` correct target C type definitions relative to generic RS/6000 defaults.
- `RELOCATABLE_NEEDS_FIXUP` ties `.fixup` generation to explicit `-mrelocatable` and `-mrelocatable-lib` usage.
- `RS6000_USE_DWARF_NUMBERING` and `POWERPC_FREEBSD` act as target markers for debug info numbering and downstream conditional compilation.

## Control Flow
There is no executable logic in the file. Its control flow is entirely declarative: when GCC assembles target specs and ABI constants, these macro redefinitions override generic `gnu-user.h` and `sysv4.h` behavior with FreeBSD-specific values.

## Dependencies
- Assumes the surrounding RS/6000 backend provides `rs6000_isa_flags`, `rs6000_isa_flags_explicit`, and `OPTION_MASK_RELOCATABLE`.
- Depends on spec fragment names such as `%(cpp_os_freebsd)` and `%(link_os_freebsd)` being defined elsewhere in the FreeBSD target stack.
- Builds on generic target defaults from shared GNU userland and RS/6000 configuration headers.

## Integration Points
- Consumed by the GCC driver when expanding preprocessing, startfile, library, and linker specs for PowerPC FreeBSD targets.
- Used by the C front end and builtin type machinery through `SIZE_TYPE` and wide-character settings.
- Affects relocation and DWARF emission decisions in backend code generation and debug-info paths.

## Risks
- The comment explicitly notes that `LINK_SHLIB_SPEC` is compensating for a wrong shared-library default in `sysv4.h`, so upstream spec changes could make this override stale.
- Type-size overrides must stay synchronized with FreeBSD system headers such as `<machine/ansi.h>` or generated headers may disagree with libc.
- The relocation-fixup condition relies on backend option-bit bookkeeping; mismatches there could suppress required `.fixup` entries or emit unnecessary ones.

## Test/Build Signals
- A correct build should show FreeBSD-specific startup and linker fragments instead of generic GNU userland ones.
- Preprocessor and target-type smoke tests should confirm `sizeof(size_t) == sizeof(unsigned int)` and 32-bit `wchar_t`.
- Relocatable-build tests using `-mrelocatable` or `-mrelocatable-lib` are the direct signal for `RELOCATABLE_NEEDS_FIXUP`.
- DWARF-oriented tests should observe standard DWARF register numbering on this target.
