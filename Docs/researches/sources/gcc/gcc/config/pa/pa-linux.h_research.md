# Research: sources/gcc/gcc/config/pa/pa-linux.h

## Purpose
This header adapts the PA backend to GNU/Linux with ELF. It defines Linux-specific builtins, linker specs, assembler conventions, function-label emission, libcall globalization, and capability flags such as GNU stack notes and libcall-backed sync operations.

## Important APIs/data structures
- `TARGET_OS_CPP_BUILTINS` delegates to `GNU_USER_TARGET_OS_CPP_BUILTINS` and asserts big-endian machine identity.
- Driver specs: `CPP_SPEC`, `ASM_SPEC`, `GLIBC_DYNAMIC_LINKER`, `LINK_SPEC`.
- Profiling and section/output definitions: `NO_DEFERRED_PROFILE_COUNTERS`, `STRING_ASM_OP`, `TEXT_SECTION_ASM_OP`, `DATA_SECTION_ASM_OP`, `BSS_SECTION_ASM_OP`.
- File/function hooks: `TARGET_ASM_FILE_START pa_linux_file_start`, custom `ASM_DECLARE_FUNCTION_NAME`, `TARGET_ASM_FUNCTION_PROLOGUE pa_linux_output_function_prologue`.
- External-libcall and GAS integration: `ASM_OUTPUT_EXTERNAL_LIBCALL`, `TARGET_GAS`, `NEED_INDICATE_EXEC_STACK`.
- Forced `HAVE_sync_compare_and_swap*` capability macros.

## Control flow
The file mainly redirects assembler and driver control flow. Linux function emission uses ELF `.type` directives, `pa_output_function_label`, and a Linux-specific function prologue hook. External libcalls are first label-encoded if necessary, then globalized so indirect calls get plabels.

## Dependencies
- Depends on PA backend helpers `pa_linux_file_start`, `pa_linux_output_function_prologue`, `pa_output_function_label`, and `pa_encode_label`.
- Assumes GNU/Linux ELF conventions and GNU assembler support.

## Integration points
- Reuses the generic PA backend but replaces the SOM/HP-UX oriented emission path with ELF/Linux behavior.
- Shares many structural patterns with `pa-netbsd.h` and `pa-openbsd.h`, especially local label prefixes and address-vector formatting.

## Risks
- Function-label and external-libcall handling are HPPA-specific and easy to get wrong because indirect calls depend on plabel encoding.
- The header hardcodes `/lib/ld.so.1`, so runtime-loader assumptions are explicit and toolchain sensitive.

## Test/build signals
- Signals include correct Linux ELF assembly output, proper `.type`/global label generation, and successful linkage of shared and static binaries.
- Atomic builtin tests should confirm the forced `HAVE_sync_compare_and_swap*` macros match actual libcall availability.
