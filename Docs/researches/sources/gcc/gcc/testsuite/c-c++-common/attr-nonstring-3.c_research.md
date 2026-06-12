# Research: sources/gcc/gcc/testsuite/c-c++-common/attr-nonstring-3.c

## Purpose
Test to exercise warnings when an array declared with attribute "nonstring" is passed to a function that expects a nul-terminated string as an argument. The test is compile-only and encodes its verdict through diagnostics, dumps, or emitted assembly. The interesting compiler surface is driven through builtins such as `__builtin_malloc`, `__builtin_memset`, `__builtin_va_list`.

## Important APIs and Data Structures
- Functions under test: `test_printf`, `test_puts`, `test_snprintf`, `test_sprintf`, `test_vsnprintf`, `test_vsprintf`, `test_strcmp`, `test_strncmp_warn`.
- Builtin entry points: `__builtin_malloc`, `__builtin_memset`, `__builtin_va_list`.
- Attribute-related surface: `__attribute__`.
- Named types or declarations that carry the scenario: `struct MemArrays`, `typedef size_t`, `typedef va_list`.
- File-scope state worth noticing: `char str[5];`; `char arr[4] NONSTRING;`; `char *ptr;`; `char *parr NONSTRING;`.

## Control Flow
`main` sets up heap buffers and drives `strncpy` past the destination boundary. The interesting control path is the interceptor and ASan write diagnostic rather than any user-defined branching.

## Dependencies
- Compiler-mode dependencies come from DejaGnu options such as `{ dg-options "-O2 -Wattributes -Wstringop-overflow -ftrack-macro-expansion=0" }  */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/attr-nonstring-3.c`, so exact source spelling and line placement are part of the contract.
- Front-end integration is expressed through expected diagnostics attached to specific statements: `T (printf (arr));             /* { dg-warning "argument 1 declared attribute .nonstring." } */`; `T (printf (parr));            /* { dg-warning "argument 1 declared attribute .nonstring." } */`; `T (printf (p->arr));          /* { dg-warning "argument 1 declared attribute .nonstring." } */`.

## Risks
- Diagnostic wording and source line stability are brittle; front-end message changes can break the test without changing semantics.

## Test and Build Signals
- Harness mode: `compile`.
- Build options/signals: `{ dg-options "-O2 -Wattributes -Wstringop-overflow -ftrack-macro-expansion=0" }  */`.
- Diagnostic expectations: `T (printf (arr));             /* { dg-warning "argument 1 declared attribute .nonstring." } */`; `T (printf (parr));            /* { dg-warning "argument 1 declared attribute .nonstring." } */`; `T (printf (p->arr));          /* { dg-warning "argument 1 declared attribute .nonstring." } */`; `T (puts (arr));               /* { dg-warning "argument 1 declared attribute .nonstring." } */`.
