# Research: sources/bcc/tools/old/offcputime.py

Source group: `group-000081-4ea710fbd56b`
Grouped report: `Docs/researches/groups/group-000081-4ea710fbd56b_research.md`

## `sources/bcc/tools/old/offcputime.py`
Purpose: first-generation off-CPU stack aggregator limited to kernel stacks and x86_64 manual unwinding. Important symbols: `key_t` with `ret[MAXDEPTH]`, `start`/`counts` maps, manual `get_frame()`, and `oncpu()` on `finish_task_switch`. Dependencies/integration: uses unrolled frame extraction instead of `BPF_STACK_TRACE`, then resolves symbols in Python. Risks/study notes: supports only PID or “user threads only” filtering, no user stacks, fixed depth 20, and architecture-specific frame walking; retained mainly as historical contrast with the modern tool.
