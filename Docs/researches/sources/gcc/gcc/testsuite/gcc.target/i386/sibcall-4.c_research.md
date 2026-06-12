# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sibcall-4.c

## Purpose
This ia32 compile-only regression for PR target/46219 checks indirect sibling-call handling through an indexed function-pointer table.

## Important APIs/Data Structures
The central data structure is `dispatch[256]`, an array of `dispatch_t` function pointers taking a `long offset`. The only function under test is `male_indirect_jump`.

## Control Flow
`male_indirect_jump` indexes into `dispatch` using `offset` and immediately calls the selected entry with the same `offset`. The pattern is a direct candidate for a tail call. The final assembler scan forbids `jmp .%eax`, catching a known bad lowering form on ia32.

## Dependencies
It depends on ia32 indirect-call lowering and sibcall optimization.

## Integration Points
This test represents dispatch-table style control flow, which is more realistic than a single global function pointer and helps cover PR 46219 specifically.

## Risks
As with similar sibcall tests, it only forbids one form rather than specifying the full ideal sequence. Backend changes could still degrade code in ways the scan does not detect.

## Test/Build Signals
Success is compile-only on ia32 with no `jmp .%eax` in the emitted assembly.
