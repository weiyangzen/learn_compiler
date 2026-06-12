# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/Wsizeof-pointer-memaccess1.c

## Purpose
This file is a GCC testsuite case for `Wsizeof-pointer-memaccess1.c` focused on optimizer and code-generation torture coverage. It is exercised through the `gcc.dg` DejaGnu harness as a `compile` testcase. Top-level source comments describe the intent as Test -Wsizeof-pointer-memaccess warnings., Test just twice, once with -O0 non-fortified, once with -O2 fortified.. It is part of the torture bucket, so the same source is intended to survive a wide optimization matrix rather than a single narrowly scripted pass. The visible callable surface centers on memset, memcpy, memmove, memcmp, strncpy, strncat, stpncpy, strndup, and 7 more. Compilation is shaped by options such as -Wall -Wno-array-bounds -Wno-sizeof-array-argument -Wno-stringop-overflow -Wno-stringop-overread -Wno-stringop-truncation.

## Important APIs/data structures
- Functions declared or defined in the file: memset, memcpy, memmove, memcmp, strncpy, strncat, stpncpy, strndup, strncmp, strncasecmp, __attribute__, f1, and 3 more.
- `extern` contracts relied on by the testcase: memset, memcpy, memmove, memcmp, strncpy, strncat, stpncpy, strndup, strncmp, strncasecmp.
- Macro definitions that shape generated variants or assertions: bos, bos0.
- Struct types exposed to parsing or optimization: A, B.
- Typedef aliases that pin ABI, builtin typing, or parser behavior: size_t, TA, PA, PTA, TB, PB, PTB.
- File-scope objects or declaration anchors: f, B.
- GCC attributes under test: __always_inline__, __gnu_inline__, __artificial__.
- Builtin or TM-specific entry points referenced directly: __builtin_object_size, __builtin___memset_chk, __builtin___memcpy_chk, __builtin___memmove_chk, __builtin___strncpy_chk, __builtin___strncat_chk, __builtin___stpncpy_chk, __builtin_alloca.

## Control flow
Control enters through memset, memcpy, memmove, memcmp, strncpy, strncat, stpncpy, strndup, and 7 more when the testcase needs executable code. Visible statement structure includes 10 `return`.

## Dependencies
Preprocessor dependencies are encoded through local macros such as bos, bos0. Attribute parsing and propagation matter through __always_inline__, __gnu_inline__, __artificial__. Builtin semantics are required for __builtin_object_size, __builtin___memset_chk, __builtin___memcpy_chk, __builtin___memmove_chk, __builtin___strncpy_chk, __builtin___strncat_chk, __builtin___stpncpy_chk, __builtin_alloca. The testcase expects external definitions or ABI contracts for memset, memcpy, memmove, memcmp, strncpy, strncat, stpncpy, strndup, strncmp, strncasecmp. Compiler pipeline dependencies are selected with options such as -Wall -Wno-array-bounds -Wno-sizeof-array-argument -Wno-stringop-overflow -Wno-stringop-overread -Wno-stringop-truncation. The file depends on surviving many optimization levels and targets without relying on one narrow pass implementation.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -Wall -Wno-array-bounds -Wno-sizeof-array-argument -Wno-stringop-overflow -Wno-stringop-overread -Wno-stringop-truncation. `dg-warning` contributes call is the same expression as the destination; did you mean to remove the addressof, call is the same expression as the destination; did you mean to dereference it, call is the same pointer type \[^\n\r\]* as the destination; expected \[^\n\r\]* or an explicit length, call is the same expression as the source; did you mean to remove the addressof, call is the same expression as the source; did you mean to dereference it, and 12 more. `dg-skip-if` appears 2 time(s) to gate targets or verify the final artifact. The source path `sources/gcc/gcc/testsuite/gcc.dg/torture/Wsizeof-pointer-memaccess1.c` integrates through the standard `gcc.dg` testsuite driver rather than a standalone build system target.

## Risks
The contract depends on exact diagnostics, so wording, caret placement, or parser recovery changes can break the testcase without a real semantic regression. Target gating indicates environment or architecture sensitivity. Builtin folding or TM lowering behavior is part of the contract, making the file sensitive to front-end and middle-end refactors. Attribute or pragma semantics are central, so propagation and parsing changes can invalidate expectations. Torture cases risk latent UB assumptions being exposed differently across targets and optimization pipelines.

## Test/build signals
Build/test signal summary: 726 source lines, 45905 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 2 `dg-skip-if` marker(s), 179 `dg-warning` marker(s), macro fixture coverage, builtin or TM coverage, attribute coverage, optimizer and code-generation torture coverage.
