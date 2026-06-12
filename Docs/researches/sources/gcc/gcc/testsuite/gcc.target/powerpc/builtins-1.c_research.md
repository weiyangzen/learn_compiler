# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/builtins-1.c

## Purpose
This compile-only stress test covers a broad Power8 Altivec/VSX builtin overload matrix and uses scan directives to lock down expected lowering patterns.

## Important APIs/Data Structures
- Defined entry points: `foo0`, `foo1`, `foo2`, `foo3`, `foo4`, `foo5`, `foo6`, `foo7`, `foo8`, `foo9`, `foo10`, `foo11`, and 145 more.
- Key builtins/intrinsics: `vec_and`, `vec_cpsgn`, `vec_mergeh`, `vec_mergel`, `vec_andc`, `vec_nor`, `vec_perm`, `vec_sel`, `vec_xor`, `vec_all_eq`, and 26 more.
- Data layout notes: Altivec/VSX vector lane types are central to the test.

## Control Flow
The control flow is intentionally shallow: wrapper functions load or forward arguments, invoke one builtin form, and return. DejaGNU inspects the emitted assembly rather than executing the code.

## Dependencies
Headers: `altivec.h`. Target gating is expressed through `/* { dg-require-effective-target powerpc_vsx } */`. Compilation settings come from `/* { dg-options "-mdejagnu-cpu=power8 -mvsx -O2" } */`; `/* { dg-additional-options "-mbig" { target powerpc64le-*-* } } */`.

## Integration Points
Backend integration is asserted through explicit assembler scans such as `{\mvcmpequd\.} 4`, `{\mvcmpgtud\.} 8`, `{\mxxland\M} 17`, `{\mxxlandc\M} 13`, `{\mvclzb\M} 2`, `{\mvclzd\M} 2`.

## Risks
Assembler scans are sensitive to backend refactors; equivalent instruction sequences can still break the expected pattern.

## Test/Build Signals
- Primary mode: compile-only.
- Harness directives: `/* { dg-do compile } */`
- Options: `/* { dg-options "-mdejagnu-cpu=power8 -mvsx -O2" } */`; `/* { dg-additional-options "-mbig" { target powerpc64le-*-* } } */`
- Target gates: `/* { dg-require-effective-target powerpc_vsx } */`
- Assembler expectations: `{\mvcmpequd\.} 4`, `{\mvcmpgtud\.} 8`, `{\mxxland\M} 17`, `{\mxxlandc\M} 13`, `{\mvclzb\M} 2`, `{\mvclzd\M} 2`, `{\mvclzw\M} 2`, `{\mvclzh\M} 2`
