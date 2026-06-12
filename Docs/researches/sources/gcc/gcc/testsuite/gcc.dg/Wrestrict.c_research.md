# Research: sources/gcc/gcc/testsuite/gcc.dg/Wrestrict.c

## Purpose
Test to verify that VLAs are handled gracefully by -Wrestrict This GCC C testsuite file targets the `Wrestrict.c` warning or diagnostic scenario. The translation unit exposes 2 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-O2 -Wrestrict" }`.

## Important APIs/Data Structures
- Functions: `void test_vla (void *d, const char *s1, const char *s2, int i, size_t n)`; `void test_vla_member (void *d, const char *s1, const char *s2, int i, size_t n)`.
- Typedefs: `typedef __SIZE_TYPE__ size_t;`.
- Preprocessor surface: `#define memcpy(d, s, n)  __builtin_memcpy (d, s, n)`; `#define strcpy(d, s)     __builtin_strcpy (d, s)`.
- Compiler builtins under test: `__builtin_memcpy`, `__builtin_strcpy`.

## Control Flow
Top-level control flow is carried by `test_vla`, `test_vla_member`. The interesting behavior is whether compilation remains warning-clean under the encoded flags. Relevant source constructs include conditional operators.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-O2 -Wrestrict" }`.
- The testcase depends on GCC builtin semantics, object-size inference, or optimization-time folding rather than linked library behavior.

## Integration Points
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- Small optimizer changes can invalidate the scenario because the warning depends on constant folding, alias reasoning, or builtin expansion details.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-O2 -Wrestrict" }`.
- Success is signaled by clean compilation under the encoded warning mode with no explicit positive diagnostic markers.
