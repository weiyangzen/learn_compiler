# Research: sources/bpf-next/tools/perf/util/bpf_skel/vmlinux/vmlinux.h

Source group: `group-004547-8057b20b40e5`
Grouped report: `Docs/researches/groups/group-004547-8057b20b40e5_research.md`

## `sources/bpf-next/tools/perf/util/bpf_skel/vmlinux/vmlinux.h`
- Purpose: reduced hand-maintained `vmlinux.h` for perf tool BPF programs, containing only needed kernel/UAPI types with CO-RE annotations.
- Important symbols/config: typedef aliases, `timespec64`, cgroup/task/perf structs, tracepoint payload structs, `struct rq`, `struct kmem_cache`, `struct zone`, `struct pglist_data`.
- Dependencies/integration: included by nearly all `.bpf.c` files in this subset.
- Risks: must stay compatible with actual kernel BTF expectations; comments note why some types live here instead of individual BPF files.
- Study notes: this file is the ABI surface for these BPF tools; mismatches here can produce verifier or CO-RE relocation failures.
