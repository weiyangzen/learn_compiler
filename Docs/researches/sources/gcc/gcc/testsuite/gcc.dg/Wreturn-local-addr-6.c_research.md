# Research: sources/gcc/gcc/testsuite/gcc.dg/Wreturn-local-addr-6.c

## Purpose
PR c/71924 - missing -Wreturn-local-addr returning alloca result This GCC C testsuite file targets the `Wreturn-local-addr-6.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, `dg-message`, not with runtime checks. The translation unit exposes 20 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-O2 -Wall" }`.

## Important APIs/Data Structures
- Functions: `void* return_memcpy (const void *s, unsigned n)`; `void* return_memcpy_cst (const void *s, unsigned n)`; `void* return_memcpy_var (const void *s, unsigned n, int i)`; `void* return_mempcpy (const void *s, unsigned n)`; `void* return_memmove_cst (unsigned n)`; `void* return_memmove_var (unsigned n, int i)`; `char* return_stpcpy (unsigned n, const char *s)`; `char* return_stpncpy (unsigned n, const char *s)` ...
- External declarations: `void* memcpy (void*, const void*, size_t);`; `void* mempcpy (void*, const void*, size_t);`; `void* memmove (void*, const void*, size_t);`; `char* stpcpy (char*, const char*);`; `char* stpncpy (char*, const char*, size_t);`; `size_t strlen (const char*);`; `size_t strnlen (const char*, size_t);`; `char* strcat (char*, const char*);` ...
- Typedefs: `typedef __SIZE_TYPE__ size_t;`.

## Control Flow
Top-level control flow is carried by `return_memcpy`, `return_memcpy_cst`, `return_memcpy_var`, `return_mempcpy`, `return_memmove_cst`, `return_memmove_var`, `return_stpcpy`, `return_stpncpy`, `return_strcat`, `return_strncat`, `return_strcpy`, `return_strcpy_plus_strlen`, `return_strcpy_cst_plus_strlen`, `return_strcpy_var_plus_strlen`, `return_strncpy`, `return_strncpy_plus_strnlen`, `return_strdup`, `return_strchr`, `return_strstr`, `return_strrchr`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Relevant source constructs include if/else conditionals.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-O2 -Wall" }`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- The file also constrains secondary notes or suppresses unwanted companion output through `char a[n]; /* { dg-message "declared here" }`; `char a[n]; /* { dg-message "declared here" }`; `char a[n]; /* { dg-message "declared here" }`; `char a[n]; /* { dg-message "declared here" }`; `char a[n]; /* { dg-message "declared here" }` ...
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- Many expectations are concentrated in one file, so a single GCC change can create wide failure blast radius within this testcase.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-O2 -Wall" }`.
- In-source diagnostic annotations: 38 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
