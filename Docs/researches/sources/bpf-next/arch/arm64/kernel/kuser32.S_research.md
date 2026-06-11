# Research: sources/bpf-next/arch/arm64/kernel/kuser32.S

Source group: `group-000732-2e5630910e6e`
Grouped report: `Docs/researches/groups/group-000732-2e5630910e6e_research.md`

## `sources/bpf-next/arch/arm64/kernel/kuser32.S`
Purpose: fixed-address AArch32 compatibility helper page implementing legacy user helpers like cmpxchg, memory barrier, and TLS readout. Important symbols are `__kuser_cmpxchg64`, `__kuser_memory_barrier`, `__kuser_cmpxchg`, `__kuser_get_tls`, and the version word `__kuser_helper_version`. Dependencies are purely on 32-bit instruction encodings and the fixed mapping performed elsewhere for compat tasks. Integration role: maintains old ARM userspace ABI expectations on arm64 compat mode. Risks are ABI permanence and security/compat tradeoffs inherent in fixed helper mappings. Study notes: helpers are emitted as raw `.inst` words, so disassembly/comments are the real documentation.
