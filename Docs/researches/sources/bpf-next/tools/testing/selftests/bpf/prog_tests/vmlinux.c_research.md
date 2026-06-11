# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/vmlinux.c

Source group: `group-004590-e88cb5a2d521`
Grouped report: `Docs/researches/groups/group-004590-e88cb5a2d521_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/vmlinux.c`
- Purpose: validates that multiple attachment styles against vmlinux/BTF-described kernel targets all fire correctly.
- Important symbols/config: `setup_hrtimer_progs()` prefers `hrtimer_start_range_ns_user` if present in BTF, retargets the fentry program, and disables autoattach for a bare `kprobe`; `nsleep()` triggers the hrtimer path.
- Dependencies/integration: uses `test_vmlinux.skel.h`, `libbpf_find_vmlinux_btf_id()`, manual `bpf_program__attach_kprobe()`, and BSS booleans set by the BPF side.
- Risks/study notes: attachment target selection is kernel-version-sensitive; successful test requires tracepoint, raw tracepoint, tp_btf, kprobe, and fentry all updating shared BSS flags.
