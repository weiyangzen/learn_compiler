# Research: sources/bpf-next/arch/parisc/kernel/vdso32/Makefile

Source group: `group-000805-f0dae76e8b49`
Grouped report: `Docs/researches/groups/group-000805-f0dae76e8b49_research.md`

## `sources/bpf-next/arch/parisc/kernel/vdso32/Makefile`
- Purpose/integration: Builds the 32-bit PA-RISC vDSO shared object, its wrapper object, and generated symbol-offset header.
- Key symbols/deps/risks/study notes: disables sanitizers/profiling, uses `CROSS32CC`, links `vdso32.so` with `vdso32.lds`, wraps it via `vdso32_wrapper.o`, and generates `include/generated/vdso32-offsets.h` from `nm` output. Study points are the custom toolchain split and the fact that this build is intentionally freestanding and stripped down.
