# Research: sources/gcc/gcc/m2/gm2-libs/cbuiltin.def

## Purpose

C-ABI definition module for builtin or libc-adjacent functions spanning memory primitives, scalar math, complex math, string/memory search utilities, and bit-count helpers.

## Important APIs/Data Structures

- `alloca` and `memcpy` expose raw stack allocation and byte copying.
- The `isfinite*`, `isinf_sign*`, `sin*`, `cos*`, `atan2*`, `sqrt*`, `fabs*`, `log*`, and `exp*` families provide scalar math across multiple floating-point widths.
- `ilogb*`, `significand*`, `modf*`, `nextafter*`, `nexttoward*`, `scalb*`, `scalbn*`, and `scalbln*` expose lower-level floating-point decomposition and scaling operations.
- `cabs*`, `carg*`, `conj*`, `cpow*`, `csqrt*`, `cexp*`, `clog*`, `csin*`, `ccos*`, `ctan*`, `casin*`, `cacos*`, and `catan*` cover complex arithmetic.
- `index`, `rindex`, `memcmp`, `memset`, `memmove`, `strcat`, `strncat`, `strcpy`, `strncpy`, `strcmp`, `strncmp`, `strlen`, `strstr`, `strpbrk`, `strspn`, `strcspn`, `strchr`, and `strrchr` map common C memory and string utilities.
- `clz`, `clzll`, `ctz`, and `ctzll` expose bit-count helpers for integer code generation.

## Control Flow

Calls are direct FFI dispatches from Modula-2 into the C runtime or compiler builtins. There is no local control flow in the definition module; correctness depends on exact type mapping between Modula-2 numeric/complex types and the corresponding C signatures.

## Dependencies

- `FROM SYSTEM IMPORT ADDRESS ;`

## Integration Points

- The interface composes with imported modules through the declared types or strings they provide, so downstream code is expected to pass values that already conform to those modules' contracts.
- The explicit export list marks this file as a stable surface that other gm2-libs modules or compiler-generated code can bind to directly.
- Because the module is declared `FOR "C"`, it is intended to bridge directly into external C symbols rather than another Modula-2 implementation unit.

## Risks

- The module is explicitly `FOR "C"` and exports unqualified names, so namespace collisions and ABI mismatches are primary integration risks.
- Several functions have families across `SHORTREAL`, `REAL`, `LONGREAL`, and complex types; a width mismatch would compile cleanly but fail semantically.
- Unsafe memory/string procedures such as `alloca`, `memcpy`, `strcpy`, and `strcat` carry the usual lifetime and bounds hazards without any Modula-2 wrapper checks.

## Test/Build Signals

Key signals are the `FOR "C"` declaration, the large unqualified export set, and the dependence on target math and libc facilities. Validation should include ABI smoke tests for representative real, long real, complex, and pointer-based routines.
