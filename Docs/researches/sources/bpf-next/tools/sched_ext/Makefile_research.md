# Research: sources/bpf-next/tools/sched_ext/Makefile

Source group: `group-004568-d7b6571aca44`
Grouped report: `Docs/researches/groups/group-004568-d7b6571aca44_research.md`

## `sources/bpf-next/tools/sched_ext/Makefile`
This is the build orchestration layer for the `sched_ext` examples: host/target libbpf builds, bpftool generation, `vmlinux.h` generation from BTF, BPF object compilation, skeleton/subskeleton generation, and final userspace binary linking. Important configuration includes LLVM/Clang target inference, cross-build split between host and target artifacts, `VMLINUX_BTF_PATHS` probing, `BPF_CFLAGS`, and the repeated `bpftool gen object` passes before skeleton generation to reach a stable linked BPF object. It integrates tightly with the kernel tools build system, `libbpf`, `bpftool`, and kernel BTF. Risks: environment fragility is high, especially around cross-compilation, missing `vmlinux`, Clang include discovery, and the assumption that repeated bpftool linking converges.
