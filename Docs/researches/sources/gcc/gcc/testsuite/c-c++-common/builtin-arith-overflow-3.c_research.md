# Research: sources/gcc/gcc/testsuite/c-c++-common/builtin-arith-overflow-3.c

## Purpose
PR c/90628. The test is compile-only and encodes its verdict through diagnostics, dumps, or emitted assembly. The interesting compiler surface is driven through builtins such as `__builtin_add_overflow`, `__builtin_mul_overflow`, `__builtin_sadd_overflow`, `__builtin_smulll_overflow`, among others.

## Important APIs and Data Structures
- Functions under test: `f1`, `f2`, `f3`, `f4`, `f5`, `f6`.
- Builtin entry points: `__builtin_add_overflow`, `__builtin_mul_overflow`, `__builtin_sadd_overflow`, `__builtin_smulll_overflow`, `__builtin_ssubl_overflow`, `__builtin_sub_overflow`.
- File-scope state worth noticing: `const int a = 1, b = 2, c = 3;`; `const long d = 4, e = 5, f = 6;`; `const long long g = 7, h = 8, i = 9;`.

## Control Flow
The file is mostly a catalogue of call forms. Each expression is meant to trigger a specific front-end diagnostic about arity, typing, qualifiers, or constant-expression handling rather than to produce a runnable program.

## Dependencies
- Target gating matters: `__builtin_sadd_overflow (a, b, &c);	/* { dg-warning "passing argument 3 of '__builtin_sadd_overflow' discards 'const' qualifier from pointer target type" "" { target c } } */`; `}	/* { dg-error "invalid conversion from 'const int\\*' to 'int\\*'" "" { target c++ } .-1 } */`; `__builtin_ssubl_overflow (d, e, &f);	/* { dg-warning "passing argument 3 of '__builtin_ssubl_overflow' discards 'const' qualifier from pointer target type" "" { target c } } */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/builtin-arith-overflow-3.c`, so exact source spelling and line placement are part of the contract.
- Front-end integration is expressed through expected diagnostics attached to specific statements: `__builtin_add_overflow (a, b, &c);	/* { dg-error "argument 3 in call to function '__builtin_add_overflow' has pointer to 'const' type" } */`; `__builtin_sub_overflow (d, e, &f);	/* { dg-error "argument 3 in call to function '__builtin_sub_overflow' has pointer to 'const' type" } */`; `__builtin_mul_overflow (g, h, &i);	/* { dg-error "argument 3 in call to function '__builtin_mul_overflow' has pointer to 'const' type" } */`.

## Risks
- Diagnostic wording and source line stability are brittle; front-end message changes can break the test without changing semantics.
- Target-specific skips or requirements show that behavior is architecture- or runtime-dependent and may not generalize across all configurations.

## Test and Build Signals
- Harness mode: `compile`.
- Diagnostic expectations: `__builtin_add_overflow (a, b, &c);	/* { dg-error "argument 3 in call to function '__builtin_add_overflow' has pointer to 'const' type" } */`; `__builtin_sub_overflow (d, e, &f);	/* { dg-error "argument 3 in call to function '__builtin_sub_overflow' has pointer to 'const' type" } */`; `__builtin_mul_overflow (g, h, &i);	/* { dg-error "argument 3 in call to function '__builtin_mul_overflow' has pointer to 'const' type" } */`; `__builtin_sadd_overflow (a, b, &c);	/* { dg-warning "passing argument 3 of '__builtin_sadd_overflow' discards 'const' qualifier from pointer target type" "" { target c } } */`.
- Target gating: `__builtin_sadd_overflow (a, b, &c);	/* { dg-warning "passing argument 3 of '__builtin_sadd_overflow' discards 'const' qualifier from pointer target type" "" { target c } } */`; `}	/* { dg-error "invalid conversion from 'const int\\*' to 'int\\*'" "" { target c++ } .-1 } */`; `__builtin_ssubl_overflow (d, e, &f);	/* { dg-warning "passing argument 3 of '__builtin_ssubl_overflow' discards 'const' qualifier from pointer target type" "" { target c } } */`; `}	/* { dg-error "invalid conversion from 'const long int\\*' to 'long int\\*'" "" { target c++ } .-1 } */`.
