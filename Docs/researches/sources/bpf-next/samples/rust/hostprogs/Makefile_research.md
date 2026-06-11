# Research: sources/bpf-next/samples/rust/hostprogs/Makefile

Source group: `group-004181-831a7966c657`
Grouped report: `Docs/researches/groups/group-004181-831a7966c657_research.md`

## `sources/bpf-next/samples/rust/hostprogs/Makefile`
- Purpose / key symbols: declares a host-side Rust program target `single`, always built when the hostprogs subdir is active; `single-rust := y` marks it as a Rust host binary.
- Dependencies / integration / risks / study notes: integrates outside the kernel-module path and demonstrates kernel build-system support for Rust host tools; minimal build glue, no extra flags.
