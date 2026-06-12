# Research: sources/gcc/gcc/testsuite/gcc.target/i386/recip-vec-sqrtf-avx.c

## Purpose
This file is a GCC `gcc.target/i386` reciprocal/rsqrt optimization and code-generation test. It is consumed in `compile` mode, so success is driven by compiler diagnostics and/or emitted assembly. The backend/codegen check is expressed with assembler patterns such as `vrsqrtps\[ \\t\]+\[^\n\]*%ymm`.

## Important APIs/Data Structures
- Primary defined functions: `t1`, `t2`, `t3`.
- Data structures/state: globals/macros-backed state `a`, `b`, `r`.
- ABI/target annotations: behavior is mostly controlled from DejaGnu options rather than in-source attributes/pragmas.

## Control Flow
Control flow is intentionally shallow: the defined helper(s) isolate the exact expression, builtin call, or ABI boundary that should trigger the target-specific behavior. Notable control constructs include `for`, which matters because the regression is exercised through that path rather than through a large program skeleton.

## Dependencies
- Headers: none explicitly included; the test relies on builtins, scalar C syntax, and DejaGnu directives.
- Harness/compiler dependencies: target options `-O2 -ffast-math -ftree-vectorize -mavx -mtune=generic -mfpmath=sse -mrecip --param max-completely-peel-times=1`.

## Integration Points
- The file plugs into the `gcc.target/i386` DejaGnu matrix and therefore exercises GCC front-end parsing, target-option propagation, and i386 back-end lowering for this narrow reproducer.
- Integration with the assembler-output verifier is explicit: DejaGnu scans the generated `.s` for patterns like `vrsqrtps\[ \\t\]+\[^\n\]*%ymm`.

## Risks
- The assembler checks are brittle to instruction spelling, thunk label naming, or optimization reshaping that preserves behavior but changes textual output.

## Test/Build Signals
- `dg-do`: compile
- `dg-options`: `-O2 -ffast-math -ftree-vectorize -mavx -mtune=generic -mfpmath=sse -mrecip --param max-completely-peel-times=1`
- Expected diagnostics: none; success is driven by compilation, execution, or assembler scanning rather than a forced message.
- Assembler expectations: `vrsqrtps\[ \\t\]+\[^\n\]*%ymm`
- Runtime/build signals: no extra runtime oracle beyond successful compile/assemble or plain process exit.
