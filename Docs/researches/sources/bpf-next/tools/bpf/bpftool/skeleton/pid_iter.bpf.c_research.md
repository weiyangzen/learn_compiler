# Research: sources/bpf-next/tools/bpf/bpftool/skeleton/pid_iter.bpf.c

Source group: `group-004417-432078b6e5b9`
Grouped report: `Docs/researches/groups/group-004417-432078b6e5b9_research.md`

## `sources/bpf-next/tools/bpf/bpftool/skeleton/pid_iter.bpf.c`
- Purpose: BPF iterator program that walks `task_file` entries and emits `(pid, object id, comm, optional bpf_cookie)` records for open BPF objects.
- Important symbols: local enum `bpf_obj_type`, `get_obj_id()`, `get_bpf_cookie()`, and `SEC("iter/task_file") int iter(...)`. `obj_type` is a volatile rodata selector supplied from userspace.
- Dependencies/integration: CO-RE program built against `vmlinux.h`, using `pid_iter.h` output layout and kernel symbols such as `bpf_prog_fops`, `bpf_map_fops`, `bpf_link_fops`, `btf_fops`. It supports bpftool’s PID/reference discovery for BPF objects.
- Risks/study notes: relies on kernel fops symbol matching and struct layouts being CO-RE-readable; link-cookie extraction only works for perf-event links when enum value exists. Good file for studying how bpftool uses iterators plus `__ksym` and `preserve_access_index` to introspect kernel-owned objects.
