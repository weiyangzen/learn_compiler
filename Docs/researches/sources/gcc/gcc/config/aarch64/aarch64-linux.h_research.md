# Research: sources/gcc/gcc/config/aarch64/aarch64-linux.h

## Purpose
This target header defines the GNU/Linux-specific driver, preprocessor, linker, sanitizer, and ABI glue for the AArch64 backend.

## Important APIs/data structures
- Macro definitions provide the whole interface: `GLIBC_DYNAMIC_LINKER`, `MUSL_DYNAMIC_LINKER`, `ASAN_CC1_SPEC`, `CC1_SPEC`, `CC1PLUS_SPEC`, `CPP_SPEC`, `LINUX_TARGET_LINK_SPEC`, `LINK_SPEC`, `GNU_USER_TARGET_MATHFILE_SPEC`, `ENDFILE_SPEC`, and `TARGET_OS_CPP_BUILTINS`.
- `TARGET_ASM_FILE_END` is redirected to `aarch64_file_end_indicate_exec_stack`.
- `TARGET_BINDS_LOCAL_P` is overridden to `default_binds_local_p_2`.
- `STACK_CHECK_STATIC_BUILTIN` is enabled.

## Control flow
- There is no runtime code; GCC’s driver and backend consume these macros during option parsing, preprocessing, linking, and asm-file finalization.
- The link spec selects endianness, ABI suffixes, dynamic linker paths, PIE/static-pie behavior, memtag linker options, and errata link specs.
- The cc1 specs inject AArch64 errata handling and ASan unwind-table behavior.

## Dependencies
- Assumes broader GNU userland target support macros such as `GNU_USER_TARGET_CC1_SPEC`, `GNU_USER_DYNAMIC_LINKER`, `GNU_USER_TARGET_ENDFILE_SPEC`, and `GNU_USER_TARGET_OS_CPP_BUILTINS`.
- Integrates with AArch64 errata spec macros and memtag sanitization option predicates.

## Integration points
- Included as part of OS-specific target configuration for `aarch64*-linux*` builds.
- Coordinates driver behavior with sanitizer support, dynamic linker selection, and ABI/endian command-line options.
- The exec-stack finalization hook connects this header to backend asm emission.

## Risks
- These string-based specs are fragile: small quoting or conditional mistakes alter linker invocation in non-obvious ways.
- The file carries policy decisions for glibc, musl, PIE, and memtag interactions; backend and runtime changes must stay aligned.
- Overriding `TARGET_BINDS_LOCAL_P` affects symbol-resolution semantics and can have ABI-visible consequences.

## Test/build signals
- This file is primarily validated by target build/link tests rather than unit tests.
- Presence of detailed `LINK_SPEC` and driver macros is a strong signal that DejaGNU driver and linker tests are the relevant regression surface.
- Static stack checking enablement and sanitizer spec injection imply interaction with feature-specific testsuites.
