# Research: sources/bpf-next/arch/s390/kernel/vdso/vgetrandom-chacha.S

Source group: `group-000870-29e81e8cca0e`
Grouped report: `Docs/researches/groups/group-000870-29e81e8cca0e_research.md`

## `sources/bpf-next/arch/s390/kernel/vdso/vgetrandom-chacha.S`
- Vectorized ChaCha20 block generator used by the s390 vDSO getrandom path.
- `__arch_chacha20_blocks_nostack` generates N 64-byte blocks using vector registers only, with alternative sequences depending on facility 148 for endianness conversion/storage strategy.
- Inputs are destination pointer, key, counter pointer, and block count; nonce is fixed to zero in this helper. Counter is incremented and written back.
- Clears sensitive vector state before return, including an early-exit alternative when temp registers were unused.
- Integration role: architecture-specific fast PRNG primitive for `__cvdso_getrandom`.
- Risks/study notes: pure assembly crypto is highly ABI/hardware-sensitive; facility-conditional alternatives and endian handling are the main study points.
