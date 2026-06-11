# Research: sources/bpf-next/tools/bpf/bpftool/cgroup.c

Source group: `group-004415-670c3ad71113`
Grouped report: `Docs/researches/groups/group-004415-670c3ad71113_research.md`

## `sources/bpf-next/tools/bpf/bpftool/cgroup.c`
- Purpose: implements `bpftool cgroup` commands for showing, traversing, attaching, and detaching BPF programs on cgroup v2 hierarchies.
- Important symbols/functions: `cgroup_attach_types[]` enumerates queried attach points; `parse_attach_type()` accepts both canonical libbpf names and legacy shorthand; `show_bpf_prog()` resolves program metadata, optional attach BTF names, and renders JSON/plain output; `do_show_tree()` walks a cgroup tree via `nftw()`.
- Dependencies: libbpf map/prog/BTF APIs, filesystem traversal (`ftw.h`, `/proc/mounts`), kernel cgroup query/attach syscalls, and shared helpers from `main.h`.
- Integration role: bpftool’s cgroup-facing operational surface for attachment inspection and management.
- Risks/study notes: many attach types may legitimately return `EINVAL`, and code treats that as expected during discovery; global `btf_vmlinux`/`btf_vmlinux_id` caching affects attach BTF name resolution; tree walk errors are flattened into sentinel returns to avoid duplicate reporting.
