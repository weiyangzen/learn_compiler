# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sibcall-6.c

## Purpose
This compile-only test checks that GCC still produces an indirect tail jump in a more complex function with substantial loop work before the final callback.

## Important APIs/Data Structures
The key signature is `ira_traverse_loop_tree`, which accepts `preorder_func` and `postorder_func` callbacks over an abstract `ira_loop_tree_node_t`. Supporting externals are `end(int)` and `doo(int)`.

## Control Flow
The function optionally calls `preorder_func`, then if `bb_p` is true executes a loop that repeatedly updates locals `r`, `h`, and `j` using `doo` and modular arithmetic. After the loop it conditionally calls `postorder_func`. The assembly scan requires a `jmp .%eax`, meaning the final callback path should be emitted as an indirect sibling jump.

## Dependencies
It depends on ia32, non-PIC code generation, function pointer callbacks, and tail-call eligibility after nontrivial frame usage.

## Integration Points
This testcase represents a more realistic optimizer workload where sibcall formation must survive substantial body code and conditional callback logic.

## Risks
Unlike the earlier tests, this one positively requires a specific jump form. If register allocation changes the chosen indirect call register, the literal pattern may become stale.

## Test/Build Signals
Success is compile-only on ia32 non-PIC targets with a `jmp .%eax` present in assembly.
