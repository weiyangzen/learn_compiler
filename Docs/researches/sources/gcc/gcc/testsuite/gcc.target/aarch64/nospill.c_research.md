# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/nospill.c

## Purpose
This file exercises AArch64 register allocation without unnecessary spills. It is a compile-mode GCC testsuite case for AArch64 whose observable result is checked through 2 assembler expectation(s) rather than reusable program output. The source defines `func_0, func_1`. The leading non-directive comment highlights: The pseudo for P is marked as moveable in the IRA pass..

## Important APIs/data structures
Primary code-visible elements are defined functions `func_0, func_1`. The file does not rely on explicit include directives. No unusual source attributes are present beyond ordinary C declarations. There are no explicit GCC builtins or Arm intrinsic calls in the source body.

## Control flow
The file primarily defines `func_0, func_1` and lets the testsuite inspect the generated compiler output for those symbols. Calls among local helpers include `func_0, func_1`. The bodies contain 0 loop(s) and 3 conditional/switch site(s), which provide the backend with the shape it must optimize or lower. There is little or no standalone program orchestration beyond feeding the optimizer or instruction selector the intended pattern.

## Dependencies
It depends on the GCC DejaGnu harness for directive handling and on an AArch64-configured compiler/assembler pair. Key option inputs are -O3.

## Integration points
The testcase integrates with the AArch64 backend, final assembler emission. Assembler regexes provide the final integration point with instruction selection, scheduling, symbol naming, or relocation emission.

## Risks
Assembler regexes may overfit instruction spelling, scheduling, or register allocation choices that are semantically interchangeable.

## Test/build signals
DejaGnu mode: `compile`. Compile/driver options: -O3. Post-build verification uses 2 assembler scan(s).
