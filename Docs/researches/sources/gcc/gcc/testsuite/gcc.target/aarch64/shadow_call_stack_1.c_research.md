# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/shadow_call_stack_1.c

## Purpose
- shadow call stack instrumentation coverage; the source comment describes it as aarch64- -vxworks has x18 as a fixed register..

## Important APIs/Data Structures
- No substantive signal was present in the source itself.

## Control Flow
- The visible source file contains almost no executable logic of its own; operational flow is delegated to included helper fragments or the test harness.

## Dependencies
- Harness-supplied build flags: `{ dg-options "-fsanitize=shadow-call-stack -fno-exceptions" }`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.

## Risks
- The main risk is backend drift: these small targeted cases encode one intended lowering strategy and may need updates when GCC legitimately changes that strategy.

## Test/Build Signals
- DejaGnu directives: `{ dg-do compile }`; `{ dg-options "-fsanitize=shadow-call-stack -fno-exceptions" }`; `{ dg-error "'-fsanitize=shadow-call-stack' requires '-ffixed-x18'" "" { target { aarch64 - - && { ! aarch64- -vxworks } } } 0 }`; `{ dg-message "sorry, unimplemented: '-fsanitize=shadow-call-stack' conflicts with the use of register x18" "" { target { aarch64- -vxworks } } 0 }`
