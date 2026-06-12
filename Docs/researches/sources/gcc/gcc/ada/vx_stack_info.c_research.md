# Research: sources/gcc/gcc/ada/vx_stack_info.c

## Purpose
This VxWorks-specific helper retrieves the current task's stack boundaries for GNAT stack checking.

## Important APIs/data structures
- Local `stack_info` contains `size`, `base`, and `end`.
- Exported routine `__gnat_get_stack_info(stack_info *vxworks_stack_info)` fills that structure from a `TASK_DESC`.

## Control flow
- The function queries the current task with `taskInfoGet(taskIdSelf(), &descriptor)` and copies `td_stackSize`, `td_pStackBase`, and `td_pStackEnd` into the caller buffer.

## Dependencies
- Depends on `<taskLib.h>` and VxWorks task descriptor layout.

## Integration points
- The comment says it is used by `s-stchop.adb`, making it a direct bridge from Ada stack-checking logic to VxWorks kernel metadata.
- Built as `vx_stack_info.o` in the Ada GCC-interface makefile.

## Risks
- Hard dependency on VxWorks kernel APIs and struct fields means header/version drift would break compilation or stack-check correctness.
- There is no error handling around `taskInfoGet`; the code assumes the current task query succeeds.

## Test/build signals
- `sources/gcc/gcc/ada/gcc-interface/Makefile.in` lists `vx_stack_info.o : vx_stack_info.c`.
- Validation is platform-specific runtime behavior on VxWorks targets rather than unit testing.
