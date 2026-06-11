# Research: sources/bpf-next/arch/s390/include/asm/stacktrace.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/stacktrace.h`
Defines user/kernel stack frame layouts, stack classification (`enum stack_type`), address checks, stack-pointer helpers, and two major call helpers: `call_on_stack()` and `call_nodat()`. This header is central for unwinding, alternate-stack execution, and DAT-off calls; packed stack layout assumptions, register-clobber macros, and explicit no-stack use in `call_nodat()` are the main risk/study areas.
