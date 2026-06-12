# Research: sources/gcc/gcc/testsuite/gcc.dg/bitfld-9.c

## Purpose
Verifies that `-funsigned-bitfields` changes the default signedness of plain integer bit-fields without changing explicitly signed or unsigned declarations. The test fills a struct with all-one bytes and checks how one-bit fields read back across many typedef aliases.

## Important APIs/Data Structures
The main data structure is `struct foo`, which enumerates one-bit fields for `char`, `short`, `int`, `long`, and `long long` spellings plus typedef aliases like `c`, `ct`, `n`, and `nt`. Runtime support comes from `memset`, `abort`, and `exit`, and one field intentionally uses `__attribute__((dummy))` to trigger an ignored-attribute warning.

## Control Flow
`main` calls `memset(&x, -1, sizeof x)` and then runs one large conditional comparing every field against its expected signed or unsigned interpretation. Any mismatch calls `abort`; otherwise the test exits successfully.

## Dependencies
Depends on the DejaGnu run harness, `-funsigned-bitfields -fsigned-char -std=gnu89`, and normal C library semantics for `memset`.

## Integration Points
Exercises GCC's C frontend rules for default bit-field signedness, typedef canonicalization, attribute handling on field declarators, and layout/readback of one-bit fields after byte-level initialization.

## Risks
A regression could affect only some declaration spellings while leaving others working, so the wide alias matrix matters. The warning on the dummy attribute also guards a specific parser/diagnostic path.

## Test/Build Signals
Primary signal is runtime correctness under `dg-do run`. Secondary signal is the expected `attribute directive ignored` warning on the dummy attribute.
