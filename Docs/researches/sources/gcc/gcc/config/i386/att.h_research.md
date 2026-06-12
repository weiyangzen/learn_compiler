# Research: sources/gcc/gcc/config/i386/att.h

## Purpose
This header defines AT&T-style assembler syntax conventions for GCC’s i386 backend. It specifies label prefixes, data directives, ASCII emission, alignment and skip directives, and symbol naming conventions used when targeting assemblers that expect AT&T syntax.

## Important APIs/data structures
Important macros include `LPREFIX`, `ASM_BYTE`, `ASM_SHORT`, `ASM_LONG`, `ASM_QUAD`, `ASM_OUTPUT_ASCII`, `ASM_OUTPUT_ALIGN`, `ASM_OUTPUT_SKIP`, `LOCAL_LABEL_PREFIX`, `ASM_GENERATE_INTERNAL_LABEL`, and `USER_LABEL_PREFIX`. `TARGET_ASM_FILE_START_FILE_DIRECTIVE` is also set here.

## Control flow
This file has only macro-driven compile-time behavior. GCC’s i386 backend expands these macros while printing assembly, and `ASM_OUTPUT_ASCII` contains the only notable procedural logic: it emits `.byte` sequences in rows of ten bytes.

## Dependencies
The header depends on GCC’s assembler-output infrastructure and on surrounding i386 backend code expecting AT&T syntax conventions. It also assumes the target assembler understands directives like `.value`, `.long`, `.quad`, `.align`, and `.set .,.+N`.

## Integration points
It integrates directly with final assembly emission for i386 targets using AT&T syntax. Symbol naming, private-label generation, constant emission, and padding behavior all pass through this header’s macros.

## Risks
Assembler syntax headers are deceptively central: a small directive change can break entire toolchains or only fail on a subset of assemblers. `ASM_OUTPUT_SKIP` is explicitly marked unsafe in text sections, so code that ignores `ASM_NO_SKIP_IN_TEXT` can produce nonzero-filled gaps.

## Test/build signals
Signals include successful generation and assembly of i386 AT&T syntax output, correct local/user symbol naming, and expected emission of string constants and alignment directives. Assembly-printing tests are the best fit because this file is pure syntax policy.
