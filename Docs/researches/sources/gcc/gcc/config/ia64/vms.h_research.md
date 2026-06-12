# Research: sources/gcc/gcc/config/ia64/vms.h

## Purpose
This file retargets IA-64 to OpenVMS. It changes OS builtins, debugging, startup files, assembler/linker specs, constructor handling, stack-check policy, pointer and integer promotion behavior, and VMS-specific ABI details such as code-address assumptions and COMDAT support.

## Important APIs/Data Structures
Core interfaces are `SUBTARGET_OS_CPP_BUILTINS`, `TARGET_DEFAULT`, `ASM_OUTPUT_DWARF_VMS_DELTA`, `STARTFILE_SPEC`, `ENDFILE_SPEC`, `LINK_SPEC`, `ASM_SPEC`, `TARGET_INIT_LIBFUNCS`, `CTOR_LIST_BEGIN`, `CRT_CALL_STATIC_FUNCTION`, `PROMOTE_MODE`, `CASE_VECTOR_MODE`, and `TARGET_VALID_POINTER_MODE`. It also exposes VMS version defaults through `VMS_DEFAULT_CRTL_VER` and `VMS_DEFAULT_VMS_VER`.

## Control Flow
The file steers several compiler phases. Preprocessing defines VMS/IA64 identity, the assembler and linker specs route code through VMS toolchain switches, constructors are emitted into `LIB$INITIALIZE#`, prologue and pointer-mode behavior are adjusted through promotion and validity hooks, and libfunc naming is redirected to `ia64_vms_init_libfuncs`.

## Dependencies
It depends on the generic IA-64 backend plus VMS-specific helpers such as `ia64_vms_init_libfuncs`, `ia64_vms_output_aligned_decl_common`, and `ia64_vms_valid_pointer_mode`. It also assumes VMS DWARF extensions and VMS runtime/startup object names that differ from ELF Unix targets.

## Integration Points
This header integrates with GCC’s driver specs, constructor/destructor emission, DWARF output, pointer validation, static stack checking, and scalar promotion rules. It is the OS layer that reshapes the generic IA-64 ABI for VMS runtime conventions and object-file expectations.

## Risks
The VMS port is sensitive because it overrides many default IA-64 assumptions at once: startup sequences, pointer widths in case vectors, constructor registration, COMDAT support, and promotion semantics. A mismatch here can yield link failures, invalid initialization order, or incorrect generated addresses on a niche target with limited test coverage.

## Test/Build Signals
Useful signals are successful VMS-targeted link lines, correct `LIB$INITIALIZE#` constructor emission, proper DWARF delta assembly, and ABI tests around promoted integers, switch tables, static stack checks, and shared-versus-static startup object selection.
