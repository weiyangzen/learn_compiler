# Research: sources/bcc/tools/old/profile.py

Source group: `group-000081-4ea710fbd56b`
Grouped report: `Docs/researches/groups/group-000081-4ea710fbd56b_research.md`

## `sources/bcc/tools/old/profile.py`
Purpose: pre-4.9 CPU profiler using perf timer sampling plus a kprobe on `perf_misc_flags()` to aggregate stacks in-kernel. Important symbols: `key_t` with kernel/user stack IDs plus kernel RIP fixup fields, `counts`, `stack_traces`, generated `PERF_TRACE_EVENT`, and Python-side kernel-stack repair logic based on `kernel_ret_ip`. Dependencies/integration: depends on `Perf.perf_event_open`, older kernel support quirks, and manual stderr guidance for failing perf setup. Risks/study notes: heavily architecture/kernel-version-sensitive, especially the interrupt-frame skipping heuristic; modern `tools/profile.py` supersedes it.
