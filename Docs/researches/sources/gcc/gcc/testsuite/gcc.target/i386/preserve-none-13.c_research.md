# Research: sources/gcc/gcc/testsuite/gcc.target/i386/preserve-none-13.c

## Purpose
This file is a GCC `gcc.target/i386` ABI and attribute-semantics test for `preserve_none` and related calling-convention attributes. It is consumed in `compile { target *-*-linux*` mode, so success is driven by compiler diagnostics and/or emitted assembly. The backend/codegen check is expressed with assembler patterns such as `jmp`, `call\[\\t \]+`, `push(?:l|q)\[\\t \]*%(?:e|r)ax`, `push(?:l|q)\[\\t \]*%(?:e|r)bx`, and 32 more.

## Important APIs/Data Structures
- Primary defined functions: `foo`.
- Data structures/state: typedefs `preserve_none`; globals/macros-backed state `bar`.
- ABI/target annotations: attributes `preserve_none`.

## Control Flow
Control flow is intentionally shallow: the defined helper(s) isolate the exact expression, builtin call, or ABI boundary that should trigger the target-specific behavior.

## Dependencies
- Headers: none explicitly included; the test relies on builtins, scalar C syntax, and DejaGnu directives.
- Harness/compiler dependencies: target options `-O2 -mtune-ctrl=^prologue_using_move,^epilogue_using_move`.

## Integration Points
- The file plugs into the `gcc.target/i386` DejaGnu matrix and therefore exercises GCC front-end parsing, target-option propagation, and i386 back-end lowering for this narrow reproducer.
- Integration with the assembler-output verifier is explicit: DejaGnu scans the generated `.s` for patterns like `jmp`, `call\[\\t \]+`, `push(?:l|q)\[\\t \]*%(?:e|r)ax`, `push(?:l|q)\[\\t \]*%(?:e|r)bx`, and 32 more.

## Risks
- The assembler checks are brittle to instruction spelling, thunk label naming, or optimization reshaping that preserves behavior but changes textual output.

## Test/Build Signals
- `dg-do`: compile { target *-*-linux*
- `dg-options`: `-O2 -mtune-ctrl=^prologue_using_move,^epilogue_using_move`
- Expected diagnostics: none; success is driven by compilation, execution, or assembler scanning rather than a forced message.
- Assembler expectations: `jmp`; `call\[\\t \]+`; `push(?:l|q)\[\\t \]*%(?:e|r)ax`; `push(?:l|q)\[\\t \]*%(?:e|r)bx`; `push(?:l|q)\[\\t \]*%(?:e|r)cx`; `push(?:l|q)\[\\t \]*%(?:e|r)dx`
- Runtime/build signals: no extra runtime oracle beyond successful compile/assemble or plain process exit.
