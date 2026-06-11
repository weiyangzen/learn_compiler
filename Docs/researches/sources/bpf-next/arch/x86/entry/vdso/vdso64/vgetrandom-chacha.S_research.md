# Research: sources/bpf-next/arch/x86/entry/vdso/vdso64/vgetrandom-chacha.S

Source group: `group-000906-6d6cd1bf233f`
Grouped report: `Docs/researches/groups/group-000906-6d6cd1bf233f_research.md`

## `sources/bpf-next/arch/x86/entry/vdso/vdso64/vgetrandom-chacha.S`
- Purpose and key symbols: stackless SSE2 ChaCha20 block generator `__arch_chacha20_blocks_nostack` for vDSO getrandom, using XMM registers and a fixed constant `"expand 32-byte k"`.
- Dependencies, integration, risks, study notes: called from generic `lib/vdso/getrandom.c` support; it avoids stack spills for secrecy/performance, updates the 64-bit counter in place, and explicitly zeroes sensitive vector registers before return, so register allocation and calling convention are the main study points.
