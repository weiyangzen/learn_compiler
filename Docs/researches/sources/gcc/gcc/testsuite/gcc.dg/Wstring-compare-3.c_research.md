# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstring-compare-3.c

## Purpose
PR middle-end/95673 - missing -Wstring-compare for an impossible strncmp test This GCC C testsuite file targets the `Wstring-compare-3.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, `dg-message`, not with runtime checks. The translation unit exposes 10 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-O2 -Wall -Wstring-compare -Wno-stringop-overread -ftrack-macro-expansion=0" }`.

## Important APIs/Data Structures
- Functions: `int nowarn_strcmp_one_use_ltz (int c)`; `int nowarn_strcmp_one_use_eqnz (int c)`; `int warn_strcmp_one_use_eqz (int c)`; `int warn_strcmp_one_use_bang (int c)`; `int warn_strcmp_one_use_bang_bang (int c)`; `_Bool warn_one_use_bool (int c)`; `int warn_strcmp_one_use_cond (int c)`; `int nowarn_strcmp_multiple_uses (int c)` ...
- External declarations: `extern int strcmp (const char*, const char*);`; `extern int strncmp (const char*, const char*, size_t);`; `void sink (int, ...);`.
- Typedefs: `typedef __SIZE_TYPE__ size_t;`.
- Key globals or file-scope declarations: `extern char a3[3];`.

## Control Flow
Top-level control flow is carried by `nowarn_strcmp_one_use_ltz`, `nowarn_strcmp_one_use_eqnz`, `warn_strcmp_one_use_eqz`, `warn_strcmp_one_use_bang`, `warn_strcmp_one_use_bang_bang`, `warn_one_use_bool`, `warn_strcmp_one_use_cond`, `nowarn_strcmp_multiple_uses`, `warn_strcmp_multiple_uses`, `warn_strncmp_multiple_uses`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Relevant source constructs include conditional operators.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-O2 -Wall -Wstring-compare -Wno-stringop-overread -ftrack-macro-expansion=0" }`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- The file also constrains secondary notes or suppresses unwanted companion output through `return n == 0; // { dg-message "in this expression" }`; `return !n; // { dg-message "in this expression" }`; `return !!n; // { dg-message "in this expression" }`; `return (_Bool)n; // { dg-message "in this expression" }`; `return n ? 3 : 5; // { dg-message "in this expression" }` ...
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- Many expectations are concentrated in one file, so a single GCC change can create wide failure blast radius within this testcase.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-O2 -Wall -Wstring-compare -Wno-stringop-overread -ftrack-macro-expansion=0" }`.
- In-source diagnostic annotations: 14 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
