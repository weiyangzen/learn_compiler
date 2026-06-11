# Research: sources/bpf-next/arch/arm64/include/asm/vectors.h

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/include/asm/vectors.h`
Purpose: declarations and selector logic for exception vector tables and branch-history hardening trampolines.

Important symbols/configuration: extern vector symbols, enum `arm64_bp_harden_el1_vectors`, per-CPU `this_cpu_vector`, `TRAMP_VALIAS`, and `arm64_get_bp_hardening_vector()`.

Dependencies/integration: tied to `entry.S` array ordering, fixmap/trampoline mappings, and CPU capability checks like `ARM64_UNMAP_KERNEL_AT_EL0`.

Risks/study notes: enum order must stay synchronized with assembly arrays. Wrong slot math would redirect exception entry to the wrong mitigation/trampoline.
