# Research: sources/gcc/include/safe-ctype.h

## Purpose
This header replaces locale-sensitive `<ctype.h>` usage with stable, table-driven character classification and case conversion. It is intended for compiler and parser code that must behave consistently across locales and for any signed/unsigned `char` value.

## Important APIs/Data Structures
The key data tables are `_sch_istable[256]`, `_sch_toupper[256]`, and `_sch_tolower[256]`. Bit flags such as `_sch_isalpha`, `_sch_isdigit`, `_sch_isidst`, and `_sch_iscppsp` define categories, and the public API is a set of uppercase macros including `ISALPHA`, `ISDIGIT`, `ISIDNUM`, `IS_SPACE_OR_NUL`, `TOUPPER`, and `TOLOWER`.

Host encoding detection is encoded through `HOST_CHARSET_ASCII`, `HOST_CHARSET_EBCDIC`, and `HOST_CHARSET_UNKNOWN`, with compile-time character-literal checks selecting `HOST_CHARSET`.

## Control Flow
There is no runtime control flow in the header beyond array indexing. Callers classify or transform a byte by masking with `0xff` and probing the relevant table entry. The header then includes `<ctype.h>` and deliberately redefines the standard names like `isalpha`, `isdigit`, `toupper`, and `tolower` to sentinel macros so that accidental use of the locale-sensitive interfaces fails visibly at compile time.

## Dependencies
The file depends on the implementation that provides the three exported tables and on `<ctype.h>` only as a namespace to neutralize. It is otherwise self-contained.

## Integration Points
This header is a parsing utility for GCC/libiberty-style code, especially lexer and preprocessor paths that need identifier and whitespace classification independent of user locale. It also serves as a policy-enforcement layer by blocking ordinary `<ctype.h>` APIs after inclusion.

## Risks
The interface is byte-oriented, so it is not suitable for multibyte or Unicode-aware classification. Any code that expects locale behavior or wide-character semantics will be wrong if ported mechanically. Because the implementation relies on external tables, mismatches between table contents and documented category meanings would be globally visible.

## Test/Build Signals
The compile-time charset detection and the deliberate `#undef`/redefine block are strong build signals. Tests should verify classification invariants for negative `char` values, locale independence, and the extra cpplib-oriented classes such as identifier-start and vertical-space handling.
