# Research: sources/gcc/gcc/config/h8300/elf.h

## Purpose
This header defines ELF-specific driver behavior for the Renesas H8/300 GCC target, including startup/end files, symbol prefixing, jump-table placement, and linker emulation selection across H8 variants.

## Important APIs/Data Structures
- Overrides:
  - `STARTFILE_SPEC`
  - `ENDFILE_SPEC`
  - `USER_LABEL_PREFIX`
  - `LINK_SPEC`
- Defines `JUMP_TABLES_IN_TEXT_SECTION (flag_pic)`.

## Control Flow
The file contributes GCC driver/spec logic:
- `STARTFILE_SPEC` selects profiling or normal crt objects and always adds `crti.o`/`crtbegin.o` when appropriate.
- `ENDFILE_SPEC` appends `crtend.o` and either `gcrtn.o` or `crtn.o` depending on `-pg`.
- `LINK_SPEC` chooses the linker emulation based on the `-ms`, `-msx`, and `-mn` option combination, mapping to `h8300helf`, `h8300hnelf`, `h8300self`, `h8300snelf`, `h8300sxelf`, or `h8300sxnelf`.
- `JUMP_TABLES_IN_TEXT_SECTION` places jump tables in text when PIC is enabled.

## Dependencies
- Requires GCC driver spec expansion and target option flags such as `flag_pic`, `-ms`, `-msx`, and `-mn`.
- Depends on the corresponding crt objects and linker emulations existing in the target toolchain.

## Integration Points
- Included by H8/300 ELF target configurations to specialize generic H8 backend behavior for ELF environments.
- Couples compiler command-line options to binutils linker emulations and startup object selection.

## Risks
- The linker-emulation matrix is option-sensitive; missing or renamed emulations in binutils would break linking.
- `USER_LABEL_PREFIX "_"` is ABI-visible and must match assembler/linker expectations.
- Profiling and PIC behavior are encoded only in specs, so regressions often appear late at link or runtime.

## Test/Build Signals
- Target link tests covering `-ms`, `-msx`, `-mn`, `-pg`, and PIC are the main signals.
- Toolchain integration issues would surface as missing crt objects or unsupported linker emulation errors.
