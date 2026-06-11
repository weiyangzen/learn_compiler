# Research: sources/bpf-next/arch/arm64/kernel/vdso/vgetrandom-chacha.S

Source group: `group-000734-2c13c506509f`
Grouped report: `Docs/researches/groups/group-000734-2c13c506509f_research.md`

## `sources/bpf-next/arch/arm64/kernel/vdso/vgetrandom-chacha.S`
Purpose: stackless NEON ChaCha20 block generator used by the vDSO getrandom fast path. `__arch_chacha20_blocks_nostack` loads constants/key/counter, runs 20 rounds using SIMD lane shuffles and rotates, writes 64-byte blocks, increments the 64-bit counter, and zeroes sensitive vector registers before returning. Dependencies are FPSIMD/NEON availability, assembler vector helpers, and a caller-provided key/counter buffer layout. Risks: crypto correctness depends on exact lane ordering and counter math, and the function intentionally avoids callee-saved SIMD registers to stay userspace-ABI-safe.
