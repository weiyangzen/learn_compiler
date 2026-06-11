# Research: sources/bpf-next/arch/arm64/kernel/patching.c

Source group: `group-000732-2e5630910e6e`
Grouped report: `Docs/researches/groups/group-000732-2e5630910e6e_research.md`

## `sources/bpf-next/arch/arm64/kernel/patching.c`
Purpose: safe live patching primitives for arm64 instruction/text writes, including RX-memory copy/set helpers and stop-machine multi-instruction patching. Important symbols are `aarch64_insn_read()`, `aarch64_insn_write()`, `aarch64_insn_write_literal_u64()`, `aarch64_insn_copy()`, `aarch64_insn_set()`, `aarch64_insn_patch_text_nosync()`, and `aarch64_insn_patch_text()`. Dependencies include fixmap temporary mappings, vmalloc page lookup, cache/I-cache maintenance, `copy_*_nofault()`, and stop-machine synchronization. Integration role: this is foundational infrastructure used by ftrace, kgdb, jump labels, module finalization, and any JIT/text mutation path. Risks are text-address classification (`core_kernel_text` vs vmalloc), page-crossing patch correctness, alignment requirements, and synchronizing instruction visibility across CPUs. Study notes: distinguish “single write + clean PoU” from the heavier stop-machine coordinated patch path.
