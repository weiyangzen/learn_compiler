# Research: sources/gcc/gcc/config/i386/freebsd.h

## Purpose
This target configuration header customizes GCC's i386/x86-64 behavior for FreeBSD ELF userland. It overrides assembler syntax, ABI-related type macros, profiling/linker specs, stack-checking features, and end-of-file assembly hooks.

## Important APIs/data structures
- Macro overrides such as `ASM_COMMENT_START`, `DEBUGGER_REGNO`, `SIZE_TYPE`, `PTRDIFF_TYPE`, `WCHAR_TYPE_SIZE`
- Driver specs: `SUBTARGET_EXTRA_SPECS`, `STARTFILE_SPEC`, `ENDFILE_SPEC`, `LINK_SPEC`
- Behavioral flags: `DEFAULT_PCC_STRUCT_RETURN`, `STACK_CHECK_STATIC_BUILTIN`, `TARGET_96_ROUND_53_LONG_DOUBLE`, `SUBTARGET_SHADOW_OFFSET`
- File-end hook: `TARGET_ASM_FILE_END file_end_indicate_exec_stack`

## Control flow
This file has no runtime logic. Its control flow is macro substitution:
1. Override defaults inherited from generic i386 and FreeBSD support headers.
2. Define FreeBSD-specific linker command fragments, including shared/static handling and dynamic linker selection.
3. Set ABI/type/profiling/debug mappings used by the frontend, middle end, and final emission code.
4. Register the file-end hook used when assembly output finishes.

## Dependencies
- Depends on surrounding GCC target machinery and FreeBSD spec macros such as `FBSD_DYNAMIC_LINKER`, `FBSD_STARTFILE_SPEC`, `FBSD_ENDFILE_SPEC`, and `FBSD_LINK_PG_NOTE`.
- Uses backend globals/macros like `TARGET_64BIT`, `TARGET_LP64`, `BITS_PER_WORD`, and debugger register maps.

## Integration points
- Consumed by GCC driver spec expansion, type-layout decisions, assembler output, sanitizer shadow mapping, and final assembly epilogue handling.
- Works jointly with generic FreeBSD and i386 headers rather than standing alone.

## Risks
- Driver spec strings are fragile; a bad `%{...}` fragment can break whole-link invocations.
- Type macro changes affect ABI and libc header compatibility.
- `TARGET_96_ROUND_53_LONG_DOUBLE` and sanitizer shadow offsets are subtle platform contracts that can break runtime correctness if changed casually.

## Test/build signals
- Main signals are successful target builds for FreeBSD and GCC tests exercising driver specs, type macros, and emitted assembly conventions.
- Link-stage regressions and startup-file selection failures are especially relevant for this file.
