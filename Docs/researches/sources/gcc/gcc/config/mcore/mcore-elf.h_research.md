# Research: sources/gcc/gcc/config/mcore/mcore-elf.h

## Purpose
This header layers ELF-specific assembler and startup policy on top of the base MCore port. It focuses on debug format selection, symbol export side effects, object/function declaration emission, constructor/destructor section naming, and default start/end files.

## Important APIs/Data Structures
Key macros and helpers:
- `DWARF2_DEBUGGING_INFO` and `PREFERRED_DEBUGGING_TYPE` force DWARF2.
- `MCORE_EXPORT_NAME(STREAM, NAME)` emits an `.exports` section entry for dllexported symbols and strips name encoding through `targetm.strip_name_encoding`.
- `ASM_DECLARE_FUNCTION_NAME` adds export metadata for functions, switches back to the function section, emits type/result directives, then labels the function.
- `ASM_DECLARE_OBJECT_NAME` and `ASM_FINISH_DECLARE_OBJECT` coordinate object type emission and size directives, including delayed size output when initializers defer declaration completion.
- `STARTFILE_SPEC` uses `crt0.o`, `crti.o`, and `crtbegin.o`.
- `ENDFILE_SPEC` adds `-lsim` unless `-mno-lsim`, then `crtend.o` and `crtn.o`.
- `FORCE_CODE_SECTION_ALIGN` inserts a branch around literal pools in `.init`/`.fini`.
- `CTORS_SECTION_ASM_OP` and `DTORS_SECTION_ASM_OP` select ELF `.ctors` and `.dtors` sections.

No new structs are introduced.

## Control Flow
Most behavior is assembler emission control:
1. Declaration macros run during var/function assembly output.
2. If `mcore_dllexport_name_p (NAME)` succeeds, the macro writes export metadata before returning to the original section.
3. Object size bookkeeping uses `size_directive_output` to avoid duplicate `.size` emission and to recover deferred cases in `ASM_FINISH_DECLARE_OBJECT`.
4. Driver spec macros select startup and shutdown files at link time.

## Dependencies
This file depends on symbols defined in the MCore backend subset:
- `mcore_dllexport_name_p`
- `targetm.strip_name_encoding`

It also relies on generic GCC/varasm state and helpers:
- `in_section`, `switch_to_section`, `function_section`
- `DECL_SIZE`, `DECL_INITIAL`, `DECL_RTL`, `TREE_TYPE`
- `ASM_OUTPUT_*` primitives
- `flag_inhibit_size_directive`, `size_directive_output`

## Integration Points
Integration points are:
- the MCore DLL attribute/name-encoding pipeline from `mcore.cc`
- ELF assembly emission for function and object definitions
- linker startup and simulator stub linking
- constructor/destructor section placement used by C++ runtime initialization

## Risks
- Export behavior is keyed off encoded symbol names, so if name encoding changes upstream the `.exports` section may silently desynchronize.
- `ENDFILE_SPEC` hardwires `-lsim`; the comment already flags this as a workaround rather than a clean linker-script solution.
- The size-directive coordination with `error_mark_node` is fragile and assumes GCC core semantics stay compatible.
- `FORCE_CODE_SECTION_ALIGN` injects raw assembly, which is sensitive to assembler syntax and section semantics.

## Test/Build Signals
- Assembler output for dllexported entities should contain `.section .exports` entries with stripped names.
- Function and object symbols should carry proper ELF type and size directives.
- Default links should include `crt0.o`, `crti.o`, `crtbegin.o`, optional `-lsim`, `crtend.o`, and `crtn.o`.
- Debug builds should prefer DWARF2 without extra target selection.
