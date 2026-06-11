# Research: sources/bpf-next/arch/powerpc/xmon/xmon.c

Source group: `group-000855-c142b145cda8`
Grouped report: `Docs/researches/groups/group-000855-c142b145cda8_research.md`

## `sources/bpf-next/arch/powerpc/xmon/xmon.c`
Purpose: full PowerPC xmon monitor/debugger implementation: entry handling, SMP coordination, breakpoints, memory/register inspection, symbol lookup, tracing/log dumping, reboot/halt hooks, and lockdown/read-only policy.

Important symbols/configuration: core state `in_xmon`, `xmon_on`, `xmon_is_ro`; breakpoint model `struct bpt`, `bpts[]`, `dabr[]`, `iabr`, `bpinstr`; SMP ownership/gating via `cpus_in_xmon`, `xmon_owner`, `xmon_gate`, `xmon_taken`; command loop `cmds()` and many subcommands; safe faultable access via `setjmp/longjmp`, `catch_memory_errors`, `catch_spr_faults`; hook installation through `xmon_init()` and early param `xmon=`.

Dependencies/integration: tied deeply into kernel debug infrastructure (`__debugger*` hooks, sysrq, debugfs), PowerPC register/MMU/breakpoint helpers, kallsyms, RTAS/OPAL/XIVE, hw breakpoints, tracing, paca, page tables, and architecture-specific instruction helpers (`ppc_inst_*`, `emulate_step()`, `patch_instruction()`).

Risks: highly privileged debugger code with many architecture and config branches; correctness depends on careful breakpoint patching, prefixed-instruction handling, exception recursion handling, and SMP ownership. Read-only mode and lockdown reduce risk but many commands can still inspect fragile state. Fault containment uses nonlocal jumps, which is hard to reason about.

Study notes: key execution path is `xmon()` -> `xmon_core()`. For breakpoint behavior, study `insert_bpts()/remove_bpts()`, `xmon_bpt()`, and `in_breakpoint_table()`. For operator surface, `help_string` and `cmds()` are the authoritative command map.
