# Research: sources/bpf-next/arch/parisc/net/Makefile

Source group: `group-000808-0e8bc6874e65`
Grouped report: `Docs/researches/groups/group-000808-0e8bc6874e65_research.md`

## `sources/bpf-next/arch/parisc/net/Makefile`
Minimal build selection for PA-RISC BPF JIT. `bpf_jit_core.o` is always built when `CONFIG_BPF_JIT=y`, with either `bpf_jit_comp64.o` or `bpf_jit_comp32.o` chosen by `CONFIG_64BIT`.

This file is the wiring layer between Kconfig and the per-ABI JIT backends. Study note: backend split is strict, while shared logic lives in `bpf_jit_core.c`/`bpf_jit.h`.
