# Research: sources/gcc/gcc/testsuite/gcc.dg/cleanup-13.c

## Purpose
Runtime regression for `cleanup` interaction with unwinding, signal frames, alternate stacks, `alloca`, or custom DWARF CFA programs.

## Important APIs/Data Structures
Defined functions: `force_unwind_stop`. Declared data types: `_Unwind_Exception, _Unwind_Context`. Macro surface: `OP_deref, SLEB128, ULEB128, VAL1, VAL2, VAL4, VAL8, OP_const1u, OP_const1s, OP_const2u`. External contracts used by the test: `char verify_it[sizeof (cfi_arch_program) - 0x80 < 0x3f80 ? 1 : -1]`. The essential API is GCC's `__attribute__((cleanup(handler)))`, sometimes combined with `_Unwind_ForcedUnwind`, `signal`/`sigaction`, `sigaltstack`, or `__builtin_alloca` to stress unwinding paths.

## Control Flow
The test installs a cleanup-decorated local and then forces stack unwinding via libunwind or a fault-triggered signal path. Cleanup handlers count executions or exit successfully, while the stop callback aborts if unwinding falls off the stack.

## Dependencies
Headers: `<unwind.h>, <stdlib.h>, <string.h>`. Primary DejaGnu controls: `dg-do run, dg-options "-fexceptions", dg-skip-if "" { "ia64-*-hpux11.*", dg-require-effective-target exceptions`. Exception-focused variants depend on libunwind entry points, signal support, and `exceptions` effective-target coverage; several also skip HP-UX where required unwind flags are missing.

## Integration Points
Crosses the front end, gimplifier, EH lowering, and sometimes OS signal or unwinder ABIs. The cleanup handler itself is the observable integration point because it must execute at exactly the right unwinding boundary.

## Risks
These files target edge cases where cleanup semantics cross optimizers, EH edges, and OS signal unwinding. Risks include missed handler execution, wrong handler argument type, duplicate cleanup runs, or broken unwind metadata.

## Test/Build Signals
Runs as an executable test. Key options: `dg-options "-fexceptions"`. Passing usually means the cleanup handler exits successfully before control can reach the trailing `abort`.
