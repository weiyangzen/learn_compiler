# Research: sources/bpf-next/arch/mips/kernel/ptrace32.c

Source group: `group-000788-21ca154bfbf9`
Grouped report: `Docs/researches/groups/group-000788-21ca154bfbf9_research.md`

## `sources/bpf-next/arch/mips/kernel/ptrace32.c`
Purpose: Compat ptrace handler for 32-bit tracer / 64-bit kernel interactions.

Important symbols/configuration: `compat_arch_ptrace`, compat-specific `PTRACE_PEEKTEXT_3264`, `PTRACE_POKEDATA_3264`, `PTRACE_GET_THREAD_AREA_3264`.

Dependencies/integration: Reuses native helpers (`ptrace_getregs`, `ptrace_setregs`, FP/watch handlers) but converts pointer/address semantics for compat callers.

Risks: Mixed-width address passing is awkward and explicitly called out as problematic; direct use of user-provided pointers to 64-bit target addresses is easy to mishandle.

Study notes: Mostly a translation shim; compare with `arch_ptrace` to see which cases need width conversion versus simple reuse.
