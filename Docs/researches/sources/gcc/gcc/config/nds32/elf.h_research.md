# Research: sources/gcc/gcc/config/nds32/elf.h

## Purpose
Defines the non-Linux ELF/newlib-style operating-system overlay for the Andes NDS32 target. It chooses linker/library specs and startup/end object policy, especially around optional constructor/destructor support.

## Important APIs/data structures
- `TARGET_LINUX_ABI 0` distinguishes this configuration from the Linux overlay.
- `LINK_SPEC` sets endianness, shared-link handling, and injects `NDS32_RELAX_SPEC`.
- `LIB_SPEC` and `LIBGCC_SPEC` link `-lc -lgloss -lgcc`.
- `STARTFILE_SPEC`, `ENDFILE_SPEC`, `STARTFILE_CXX_SPEC`, `ENDFILE_CXX_SPEC` select `crt0` vs `crt1/crtbegin1/crtend1` depending on ctor/dtor settings, coverage, and `mcrt-arg`.

## Control flow
- Link flow is declarative: endianness flags, `-shared`, and relax behavior are injected by `LINK_SPEC`.
- Startup-object control has two compile-time branches:
  - With `TARGET_DEFAULT_CTOR_DTOR`, constructor/destructor support is the default and `-mno-ctor-dtor` opts out.
  - Without it, ctor/dtor support is opt-in via `-mctor-dtor` or `coverage`.
- C++ uses dedicated `STARTFILE_CXX_SPEC`/`ENDFILE_CXX_SPEC`, keeping ctor/dtor startup enabled by default independent of the C branch.

## Dependencies
- Depends on generic NDS32 target definitions and spec fragments like `NDS32_RELAX_SPEC`.
- Assumes the named crt objects and `libgloss` are present in the target runtime environment.
- The semantics of `TARGET_DEFAULT_CTOR_DTOR` are documented as coming from `config.gcc`.

## Integration points
- Used for bare-metal or non-Linux NDS32 toolchains.
- Coordinates GCC-provided `crtbegin1.o`/`crtend1.o` with libc/newlib-provided `crt0.o`, `crt1.o`, `crti.o`, `crtn.o`, and `crtarg.o`.

## Risks
- Constructor/destructor behavior is split across compile-time configuration and command-line options, which is easy to misconfigure.
- The file assumes runtime startup files are named and packaged exactly as documented.
- `coverage` implicitly forces the ctor/dtor startup path in the non-default branch, which could surprise users reading only `-mctor-dtor` docs.

## Test/build signals
- Link tests should cover:
  - default startup path,
  - `-mctor-dtor`,
  - `-mno-ctor-dtor`,
  - `coverage`,
  - `mcrt-arg`.
- Endianness and relax flags should appear in linker invocations as specified.
