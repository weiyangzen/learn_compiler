# Research: sources/bpf-next/kernel/bpf/Makefile

Source group: `group-003898-fd943bc7291b`
Grouped report: `Docs/researches/groups/group-003898-fd943bc7291b_research.md`

## `sources/bpf-next/kernel/bpf/Makefile`
- Purpose: build manifest for `kernel/bpf/`, including config-dependent object selection and a few compilation workarounds.
- Important configuration: `obj-y := core.o`; major feature groups gated by `CONFIG_BPF_SYSCALL`, `CONFIG_BPF_JIT`, `CONFIG_NET`, `CONFIG_PERF_EVENTS`, `CONFIG_CGROUPS`, `CONFIG_INET`, `CONFIG_SYSFS`, `CONFIG_DMA_SHARED_BUFFER`, `CONFIG_BPF_LSM`.
- Special handling: `core.o` gets `-fno-gcse` on x86 GCC unless `CONFIG_BPF_JIT_ALWAYS_ON=y`; several hot-path files remove ftrace flags via `CFLAGS_REMOVE_*`.
- Integration role: ties Kconfig switches to concrete verifier/map/JIT/iterator/storage/object files.
- Risks: object order matters in at least one visible case: `bpf_lsm_proto.o` must precede `bpf_lsm.o` to influence BTF generation via `pahole` dedup behavior.
- Study notes: this file is the quickest inventory of subsystem slices: verifier (`verifier.o`, `backtrack.o`, `states.o`), maps (`arraymap.o`, `hashtab.o`, `arena.o`, etc.), iterators, BTF, JIT support.
