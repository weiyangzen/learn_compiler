# Research: sources/gcc/gcc/config/vxworks/vxworks-predef.h

## Purpose
This header injects predefined feature macros and, on VxWorks 7 systems with VSB configuration metadata, derives `TOOL` and `TOOL_FAMILY` values that system headers expect to match the underlying Wind River toolchain personality.

## Important APIs/data structures
- Language/environment macros: `__STDC_IEC_559__`, `__STDC_IEC_559_COMPLEX__`, `__STDC_ISO_10646__`.
- VSB-driven toolchain inference via `config/autoconf.h`.
- Personality macros: `TOOL_FAMILY` and `TOOL`.

## Control flow
The header first defines floating-point and Unicode-related standard macros. If `_VSB_CONFIG_FILE` is defined, it undefines any preexisting `TOOL`/`TOOL_FAMILY`, includes `config/autoconf.h`, and sets the personality to `llvm` or `gnu` based on `_WRS_CONFIG_PRI_*` flags, then aliases `TOOL` to `TOOL_FAMILY`.

## Dependencies
It depends on the VxWorks VSB `config/autoconf.h` header and on those `_WRS_CONFIG_PRI_*` configuration macros. It is otherwise standalone.

## Integration points
`vxworks.h`’s OS builtin strategy for VxWorks 7 expects runtime/system-header personality to be inferred rather than hardcoded. This header is how wrapped system headers learn the correct `TOOL` values.

## Risks
If VSB configuration macros change naming or additional personalities are introduced, the inference logic could become incomplete. The hardcoded standard feature macros also assume the targeted VxWorks C library matches those contracts.

## Test/build signals
Preprocessor tests on VxWorks 7 that inspect `TOOL`, `TOOL_FAMILY`, and standard feature macros are the best signal. Successful compilation of system headers that branch on those macros is a practical integration check.
