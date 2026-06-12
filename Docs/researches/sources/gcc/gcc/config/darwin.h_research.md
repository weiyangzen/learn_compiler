# Research: sources/gcc/gcc/config/darwin.h

## Purpose
Defines the Darwin target configuration layer for GCC. The header encodes object-format assumptions, type definitions, driver and linker specs, assembler behavior, Mach-O symbol semantics, section-selection hooks, pragma/include hook wiring, and many target macro overrides shared by Darwin subtargets.

## Important APIs/Data Structures
- Core target identity and types: `OBJECT_FORMAT_MACHO`, `SIZE_TYPE`, `PTRDIFF_TYPE`, `WCHAR_TYPE`, integer-width macros, `NEXT_OBJC_RUNTIME`.
- Large driver/linker spec blocks such as `SUBTARGET_DRIVER_SELF_SPECS`, `LINK_COMMAND_SPEC`, `LINK_SPEC`, `STARTFILE_SPEC`, `REAL_LIBGCC_SPEC`, `SYSROOT_SPEC`, and `DARWIN_*` helper spec macros.
- Mach-O symbol flag macros: `MACHO_SYMBOL_FLAG_VARIABLE`, `_MUST_INDIRECT`, `_DEFINED`, `_HIDDEN_VIS`, `_LINKER_VIS`, `_INDIRECTION`, `_STATIC`.
- `enum machopic_addr_class` describing defined/undefined function/data symbol classes under Mach-O PIC.
- Section integration:
  - `enum darwin_section_enum` generated from `darwin-sections.def`
  - `darwin_sections[NUM_DARWIN_SECTIONS]`
  - hook macros for section selection and emission.
- Hook wiring for pragmas, include registration, visibility, DWARF, EH, CFString builtins, and driver initialization.

## Control Flow
- Runtime control mostly happens elsewhere; this header supplies the policy through macro expansion.
- GCC's driver, asm output, and target hook tables read these macros to decide:
  - how Darwin command lines are rewritten,
  - which startup files and libraries are linked,
  - how labels, weak definitions, and visibility are emitted,
  - which helper functions from `darwin.cc`/`darwin-c.cc` are invoked.
- `DARWIN_REGISTER_TARGET_PRAGMAS()` is the one macro with obvious procedural flow: it conditionally registers pragmas and preprocess-only behavior.

## Dependencies
- Depends on many GCC-wide macros, driver spec facilities, assembler hook names, and Darwin helper functions declared in `darwin-protos.h`.
- Includes `darwin-sections.def` indirectly to build the section enum.
- Assumes external version macros like `LD64_HAS_*`, `DARWIN_AT_RPATH`, `DEF_MIN_OSX_VERSION`, and linker tool version strings are defined by the build configuration.

## Integration Points
- Central contract between the driver (`darwin-driver.cc`), back end (`darwin.cc`), and C-family front end support (`darwin-c.cc`).
- Architecture-specific Darwin target headers layer on top of this common policy and may redefine defaults like `DARWIN_X86`, `DARWIN_PPC`, or alignment limits.
- Language front ends inherit include, pragma, and builtin behavior through the hook macros defined here.

## Risks
- Spec strings are dense and encode a large amount of Darwin policy; changes are hard to validate by inspection alone.
- The file mixes old-toolchain compatibility, modern linker features, ObjC runtime rules, and library-selection logic, so maintenance errors can cross subsystem boundaries.
- Many behaviors are macro-only; debugging them requires understanding GCC spec processing rather than normal C++ call flow.

## Test/Build Signals
- No direct tests live in the header.
- The main signals are successful driver option rewriting, correct Darwin link/asm command construction, and correct hook binding at compile time.
- Because the file is central, even small syntax or macro errors would break Darwin target builds broadly.
