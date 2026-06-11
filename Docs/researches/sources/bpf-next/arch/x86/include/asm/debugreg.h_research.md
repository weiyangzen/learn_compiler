# Research: sources/bpf-next/arch/x86/include/asm/debugreg.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/debugreg.h`
- Purpose: accessors and helpers for x86 debug registers DR0-DR7 and DEBUGCTL MSR state.
- Important symbols: `DR7_FIXED_1`, `native_get_debugreg()`, `native_set_debugreg()`, `hw_breakpoint_disable()`, `hw_breakpoint_active()`, `local_db_save()/restore()`, AMD address-mask helpers, `get_debugctlmsr()`, `update_debugctlmsr()`.
- Dependencies/integration: used by ptrace/hw-breakpoint/entry code; depends on percpu `cpu_dr7`, MSR helpers, and feature bits.
- Risks/study notes: comments explain why DR7 accesses are `asm volatile` under SEV-ES/#VC concerns; `local_db_save()` intentionally skips work in some hypervisor cases.
