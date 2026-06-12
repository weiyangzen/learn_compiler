# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/altivec-7.c

## Purpose
- This file is a GCC target testsuite case for the PowerPC backend, including ISA-specific builtins and code generation. It runs in `compile { target powerpc*-*-* }` mode and concentrates on AltiVec/VMX language support, builtins, vector semantics, and instruction selection.
- The active test flags are `-maltivec`, so the behavior being checked is tied to a specific optimization/ISA configuration.
- The leading source comment frames the intent as: Origin: Aldy Hernandez <aldyh@redhat.com>.
- The concrete surface under test is the code in `main`.

## Important APIs/data structures
- Functions defined in the file: `main`.
- Declared types and vector forms: `vector pixel`, `vector signed`, `vector unsigned`, `vector bool`, `vector float`.
- Macros and compile-time constants: none.
- Builtins, intrinsics, or special runtime hooks: none.
- Included headers or source fragments: `<altivec.h>`; file-scope globals/constants: `intp`, `var_int`, `uintp`, `varpixel`, `vecchar`, `vecint`, `vecshort`, `vecuchar`, and 7 more.

## Control flow
- The operational flow is spread across 1 function(s): `main`.
- The generated program shape is almost entirely straight-line, which makes the assembly scans easier to attribute to a single idiom.

## Dependencies
- Direct source dependencies: headers/fragments `<altivec.h>` and external symbols none.
- Test-harness dependencies from DejaGnu directives: dg-require-effective-target: powerpc_altivec.
- The dependency surface is mostly the target backend itself rather than a large library stack.

## Integration points
- The file integrates with GCC through `gcc.target/powerpc` target-specific expectations; any backend change that affects instruction names, ABI lowering, or builtin expansion can flip this test.
- Integration with the assembler output validator is explicit: `{ scan-assembler-times "vpkpx" 2 }`, `{ scan-assembler-times "vmulesb" 1 }`, `{ scan-assembler-times "vmulosb" 1 }`, `{ scan-assembler-times {\mlvx\M} 42 { target { ! powerpc_vsx } } }`, `{ scan-assembler-times {\mlxv} 0 { target { ! powerpc_vsx } } }`, and 16 more.

## Risks
- The main maintenance risk is brittleness: exact assembler regexes can fail after harmless instruction renaming, scheduling changes, or alternative-but-correct expansions.
- The test is configuration-sensitive; changing optimization level, CPU/SM selection, or target feature flags may legitimately change the generated form.
- Pure compile/assemble coverage does not prove runtime semantics, so a backend could still generate a wrong-but-pattern-matching sequence.

## Test/build signals
- Mode and flags: `dg-do` -> `compile { target powerpc*-*-* }`; options -> `-maltivec`.
- Target gating: required effective targets `powerpc_altivec`; skip/xfail clauses none.
- End-of-test checks: `{ scan-assembler-times "vpkpx" 2 }`, `{ scan-assembler-times "vmulesb" 1 }`, `{ scan-assembler-times "vmulosb" 1 }`, `{ scan-assembler-times {\mlvx\M} 42 { target { ! powerpc_vsx } } }`, `{ scan-assembler-times {\mlxv} 0 { target { ! powerpc_vsx } } }`, `{ scan-assembler-times {\mlvx\M} 0 { target powerpc_vsx } }`, and 15 more.
- The dominant signal is static: success means the file compiles/assembles and the post-pass regex checks match the generated output.
