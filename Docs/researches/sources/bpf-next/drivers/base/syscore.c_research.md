# Research: sources/bpf-next/drivers/base/syscore.c

Source group: `group-001058-bb614553469c`
Grouped report: `Docs/researches/groups/group-001058-bb614553469c_research.md`

## `sources/bpf-next/drivers/base/syscore.c`
- Purpose: registration and execution of system-core suspend/resume/shutdown callbacks.
- Important symbols/config: `register_syscore()`, `unregister_syscore()`, `syscore_suspend()`, `syscore_resume()`, `syscore_shutdown()`, global `syscore_list`.
- Dependencies: mutex/list primitives, PM sleep helpers, `trace_suspend_resume`.
- Integration role: late suspend/resume layer for code that must run with one CPU online and interrupts disabled, plus shutdown ordering.
- Risks/study notes: suspend callbacks execute in reverse registration order and resumes on failure continue from the failed point onward; shutdown is mutex-protected, but suspend/resume themselves rely on execution context guarantees rather than the mutex.
