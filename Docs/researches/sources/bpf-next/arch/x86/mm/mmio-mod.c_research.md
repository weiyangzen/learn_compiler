# Research: sources/bpf-next/arch/x86/mm/mmio-mod.c

Source group: `group-000949-c05c2368a0db`
Grouped report: `Docs/researches/groups/group-000949-c05c2368a0db_research.md`

## `sources/bpf-next/arch/x86/mm/mmio-mod.c`
- Purpose: high-level mmiotrace module built on kmmio; tracks ioremap/iounmap events and logs traced MMIO reads/writes with optional instruction-pointer capture.
- Important symbols/config: per-CPU `trap_reason` and `mmiotrace_rw`, `pre()`/`post()` kmmio callbacks, `mmiotrace_ioremap()`/`mmiotrace_iounmap()`, trace-list management, and enable/disable control with optional CPU hotplug downing for better capture fidelity. Module params: `filter_offset`, `nommiotrace`, `trace_pc`.
- Dependencies/integration/risks/study notes: depends on `kmmio`, instruction decoder helpers from `pf_in.h`, mmiotrace backends, and CPU hotplug. Risk is incomplete tracing on SMP because pages are temporarily re-enabled during single-step; the code explicitly warns and tries to force quasi-uniprocessor mode.
