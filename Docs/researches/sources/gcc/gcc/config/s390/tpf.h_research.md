# Research: sources/gcc/gcc/config/s390/tpf.h

## Purpose
This header specializes the S/390 backend for the z/TPF operating system. It overrides target defaults, startup/link specs, predefined macros, profiling behavior, and several ABI/runtime assumptions to fit the TPF environment.

## Important APIs/Data Structures
- Target identity macros: `TARGET_TPF`, `TARGET_POSIX_IO`, and `TARGET_DEFAULT`.
- ABI type overrides: `SIZE_TYPE`, `PTRDIFF_TYPE`, `WCHAR_TYPE`, and `WCHAR_TYPE_SIZE`.
- OS/runtime hooks: `TARGET_OS_CPP_BUILTINS`, `ASM_PREFERRED_EH_DATA_FORMAT`, `TARGET_LIBC_HAS_FUNCTION`.
- Driver specs: `STARTFILE_SPEC`, `ENDFILE_SPEC`, `CC1_SPEC`, `ASM_SPEC`, `LIB_SPEC`, `ENTRY_SPEC`, and `LINK_SPEC`.
- Trace facility constants: `TPF_TRACE_PROLOGUE_CHECK`, `TPF_TRACE_EPILOGUE_CHECK`, and related target/skip addresses.

## Control Flow
- Inclusion rewrites the base target into a TPF-flavored default: 64-bit, z/Architecture, hard DFP, standard backchain, and TPF profiling enabled.
- The assembler spec rewrites `-march=arch*` options into older CPU names for compatibility with older binutils.
- Linking is forced through shared-mode logic, injects a TPF-specific entry-point choice, and rejects `-static`.
- The builtin hook defines `tpf`, `system=tpf`, and `__ELF__` so preprocessing matches the OS model.

## Dependencies
- Depends on `s390.h` option-mask constants such as `MASK_TPF_PROFILING`, `MASK_64BIT`, `MASK_ZARCH`, and `MASK_BACKCHAIN`.
- Uses DWARF EH encoding constants and GCC driver-spec infrastructure.
- Assumes specific CRT objects and IBM-provided library names are available in the target runtime.

## Integration Points
- Included by the z/TPF target configuration to override the common S/390 backend.
- Coordinates compiler defaults with assembler naming, linker emulation, runtime startup files, and profiling/tracing support.
- Affects both user-visible predefined macros and backend-generated tracing/prologue behavior.

## Risks
- The file contains many hardcoded runtime contracts: stack-pointer offset, library names, entry symbols, and lowcore trace addresses.
- Because all non-shared linking is rejected, build systems that assume `-static` support will fail late at link time.
- Rewriting `-march=` values for older binutils is pragmatic but brittle if architecture naming changes again.

## Test/Build Signals
- A valid z/TPF toolchain must link with the listed CRT and library names and accept the forced shared-linking model.
- Preprocessor tests should confirm `tpf` and `__ELF__` builtins.
- Runtime-facing checks should cover backchain generation, TPF profiling defaults, EH pointer encoding, and trace-instrumented prologue/epilogue behavior.
