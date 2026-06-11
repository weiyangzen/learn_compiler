# Research: sources/bpf-next/arch/xtensa/kernel/stacktrace.c

Source group: `group-000958-5d0667b87d22`
Grouped report: `Docs/researches/groups/group-000958-5d0667b87d22_research.md`

## `sources/bpf-next/arch/xtensa/kernel/stacktrace.c`
- Purpose: kernel/user backtrace walking, generic stack walking, stack trace capture, and `return_address()` support.
- Key symbols/config: `xtensa_backtrace_user()` reconstructs call chains from register windows plus spilled stack frames; `xtensa_backtrace_kernel()` crosses from kernel exception return into user backtrace when it sees `common_exception_return`. `walk_stackframe()` is the basic kernel stack walker used by `save_stack_trace*()` and `return_address()`.
- Dependencies/integration: depends on Xtensa spill format macros (`SPILL_SLOT`, `MAKE_PC_FROM_RA`), exception frame conventions, `spill_registers()`, and optional perf/stacktrace configs.
- Risks/study notes: unwinding logic is architecture-specific and assumes stack/register window integrity. User backtrace stops on access faults or ABI mismatches, so partial traces are expected and not necessarily bugs.
