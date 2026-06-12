# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstring-compare-2.c

## Purpose
PR tree-optimization/90879 - fold zero-equality of strcmp between a longer string and a smaller array Test for a warning for strcmp of a longer string against smaller array. This GCC C testsuite file targets the `Wstring-compare-2.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, `dg-bogus`, not with runtime checks. The translation unit exposes 6 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-O2 -Wall -Wstring-compare -Wno-stringop-truncation -ftrack-macro-expansion=0" }`.

## Important APIs/Data Structures
- Functions: `void test_string_cst (void)`; `void test_string_cst_off_cst (void)`; `while (0) void test_string_exact_length (void)`; `void test_string_min_length (void)`; `int test_strncmp_str_lit_var (const char *s, long n)`; `int test_strlen_strncmp_str_lit_var (const char *s, long n)`.
- External declarations: `extern void* memcpy (void*, const void*, size_t);`; `extern int strcmp (const char*, const char*);`; `extern size_t strlen (const char*);`; `extern char* strcpy (char*, const char*);`; `extern char* strncpy (char*, const char*, size_t);`; `extern int strncmp (const char*, const char*, size_t);`; `void sink (int, ...);`.
- Typedefs: `typedef __SIZE_TYPE__ size_t;`.
- Key globals or file-scope declarations: `extern char a1[1], a2[2], a3[3], a4[4], a5[5], a6[6], a7[7], a8[8], a9[9];`.
- Preprocessor surface: `#define sink(...) sink (__LINE__, __VA_ARGS__)`; `#define T(a, b) sink (0 == strcmp (a, b))`; `#undef T`; `#define T(s, n, a)					\`.
- Compiler builtins under test: `__builtin_strlen`.

## Control Flow
Top-level control flow is carried by `test_string_cst`, `test_string_cst_off_cst`, `test_string_exact_length`, `test_string_min_length`, `test_strncmp_str_lit_var`, `test_strlen_strncmp_str_lit_var`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Relevant source constructs include if/else conditionals, while/do-while loops, conditional operators.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-O2 -Wall -Wstring-compare -Wno-stringop-truncation -ftrack-macro-expansion=0" }`.
- The testcase depends on GCC builtin semantics, object-size inference, or optimization-time folding rather than linked library behavior.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- The file also constrains secondary notes or suppresses unwanted companion output through `if (strncmp (s, "123456", n) == 0) // { dg-bogus "\\\[-Wstring-compare" }`; `if (strncmp (s, "123456", n) == 0) // { dg-bogus "\\\[-Wstring-compare" }`.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- Small optimizer changes can invalidate the scenario because the warning depends on constant folding, alias reasoning, or builtin expansion details.
- Many expectations are concentrated in one file, so a single GCC change can create wide failure blast radius within this testcase.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-O2 -Wall -Wstring-compare -Wno-stringop-truncation -ftrack-macro-expansion=0" }`.
- In-source diagnostic annotations: 19 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
