# Research: sources/gcc/gcc/testsuite/go.test/test/fixedbugs/issue15609.dir/call_386.s

## Purpose
This Go assembler file is a minimal 386 repro for issue 15609. It defines an indirect call through a global function pointer so the testsuite can verify correct code generation/relocation on 32-bit x86.

## Important APIs/Data Structures
- Includes `textflag.h` for Go assembler symbols and flags.
- `DATA ·pointer(SB)/4, $·target(SB)` initializes a 4-byte function pointer.
- `GLOBL ·pointer(SB),RODATA,$4` exposes the pointer as readonly data.
- `TEXT ·jump(SB),NOSPLIT,$4` defines `jump`, which executes `CALL *·pointer(SB)` and `RET`.

## Control Flow
- The assembler initializes `pointer` to the address of `target`.
- Calling `jump` performs an indirect call via that global pointer and then returns.
- There is no stack-growth path because `NOSPLIT` is set.

## Dependencies
- Depends on Go assembler syntax and the companion Go sources in the issue testcase directory.
- Architecture-specific to 386 because of the 4-byte pointer width.

## Integration Points
- Used as one architecture variant of the same bug repro; `call_amd64.s` is the 64-bit sibling.
- The symbol names `pointer`, `target`, and `jump` must match the surrounding test harness.

## Risks
- Extremely target-specific; pointer size and calling convention are hard-coded.
- Small assembler repros are brittle if symbol naming or Go assembler directives change.

## Test/Build Signals
- Located under `fixedbugs/issue15609.dir`, so the expected signal is that the prior bug stays fixed on 386.
- Successful assembly and correct indirect control transfer are the key outcomes.
