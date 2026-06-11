# Research: sources/bpf-next/samples/bpf/tracex5.bpf.c

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/tracex5.bpf.c`
- Purpose: seccomp-path tracing sample showing BPF tail calls keyed by syscall number.
- Key pieces: `progs` is a `BPF_MAP_TYPE_PROG_ARRAY`; `bpf_prog1()` hooks `__seccomp_filter`, extracts syscall number, and tail-calls into per-syscall programs; handlers for `write`, `read`, and optionally `mmap`/`mmap2` inspect `struct seccomp_data` and print selected calls.
- Integration/risk/study notes: paired with `tracex5_user.c`, which populates `progs` and installs a trivial seccomp filter to force the kernel path; depends on `syscall_nrs.h`-generated section names like `kprobe/<nr>`; kprobe target and seccomp internals are not stable ABI.
