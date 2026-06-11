# Research: sources/bpftool/src/skeleton/pid_iter.bpf.c

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftool/src/skeleton/pid_iter.bpf.c`
- Purpose: eBPF iterator program that walks task file descriptors and emits object reference records.
- Important symbols/configuration: `obj_type` rodata selector, `get_obj_id()`, `get_bpf_cookie()`, and `SEC("iter/task_file") int iter(...)`.
- Dependencies/integration: Consumed by the userspace code in `pids.c`; relies on CO-RE against kernel file/object structures and exported `*_fops` ksyms.
- Risks and study notes: Link cookie extraction only works for perf-event links and only when the enum value exists; file-op matching is kernel-structure dependent, hence the CO-RE local type mirrors.
