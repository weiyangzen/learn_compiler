# Research: sources/bpftool/src/skeleton/pid_iter.h

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftool/src/skeleton/pid_iter.h`
- Purpose: Shared ABI struct between the iterator BPF program and userspace reader.
- Important symbols/configuration: `struct pid_iter_entry` with `id`, `pid`, `bpf_cookie`, `has_bpf_cookie`, and `comm[16]`.
- Dependencies/integration: Included by both `pid_iter.bpf.c` and `pids.c`.
- Risks and study notes: Layout must stay exactly synchronized across kernel/userspace compilation units; comment explicitly says enum/object definitions must match `main.h`.
