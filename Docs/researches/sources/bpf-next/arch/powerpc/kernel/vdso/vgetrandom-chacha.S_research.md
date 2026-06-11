# Research: sources/bpf-next/arch/powerpc/kernel/vdso/vgetrandom-chacha.S

Source group: `group-000826-3b58d526b068`
Grouped report: `Docs/researches/groups/group-000826-3b58d526b068_research.md`

## `sources/bpf-next/arch/powerpc/kernel/vdso/vgetrandom-chacha.S`
- Purpose: stack-minimizing PowerPC implementation of ChaCha20 block generation for vDSO getrandom support.
- Important symbols/config: `__arch_chacha20_blocks_nostack` reads an 8-word key plus 64-bit counter, runs 10 double-rounds using the `quarterround4` macro over 16 state registers, writes 64-byte blocks, and updates the counter in place. PPC32/PPC64 and endianness paths differ in save/restore and stores.
- Integration/risk/study notes: performance-sensitive cryptographic primitive used by generic vDSO getrandom code. The file claims “does not spill to the stack” conceptually, but it still saves callee-saved state and the counter pointer around execution; the practical point is no per-round state spilling.
