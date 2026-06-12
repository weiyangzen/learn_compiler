# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/abi-callee-saved-2-zcmp.c

## Purpose
This compile-only test validates RVV callee-saved register preservation using a compressed push/pop (`zcmp`) sequence.

## Important APIs/Data Structures
The important surface is not a library API but the expected save/restore instruction sequence around `foo1`, `foo2`, `foo3`. Representative assembly obligations include `foo1`, `cm.push`, `call`, `cm.popret`, `foo2`, `csrr`, and 2 more.

## Control Flow
The C bodies are intentionally small: a wrapper either forwards an RVV argument to another function or allocates local storage before making a call. That forces GCC to decide whether the vector callee-saved bank (`v1-v7`, `v24-v31`) must be spilled and how the stack frame should be built.

## Dependencies
These files depend on `riscv_vector.h`, RVV-enabled target options, and strict `check-function-bodies` patterns that lock down the exact prologue/epilogue shape.

## Integration Points
They sit at the intersection of the vector calling convention, frame lowering, and optional code-generation features like `-msave-restore`, `-mrvv-vector-bits=zvl`, and `zcmp` compressed push/pop support.

## Risks
The core risks are incomplete preservation of the vector callee-saved set, incorrect dynamic stack adjustment based on `vlenb`, and backend feature interactions that accidentally change the save/restore sequence.

## Test/Build Signals
mode: compile  options: "-O1 -march=rv64gv_zfh_zca_zcmp -mabi=lp64d -fno-shrink-wrap-separate"  post-compile checks: check-function-bodies "**" ""
