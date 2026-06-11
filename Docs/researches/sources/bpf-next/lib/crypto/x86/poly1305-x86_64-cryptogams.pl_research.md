# Research: sources/bpf-next/lib/crypto/x86/poly1305-x86_64-cryptogams.pl

Source group: `group-003967-6d218fc5f2ce`
Grouped report: `Docs/researches/groups/group-003967-6d218fc5f2ce_research.md`

## `sources/bpf-next/lib/crypto/x86/poly1305-x86_64-cryptogams.pl`
- Perl code generator for x86_64 Poly1305 assembly; emits scalar, AVX, AVX2, AVX512, and VPMADD52/base-2^44 paths plus Win64 SEH metadata and non-kernel ChaCha20-Poly1305 XOR helpers.
- Key generated entrypoints are `poly1305_init_x86_64`, `poly1305_blocks_x86_64`, `poly1305_emit_x86_64`, `poly1305_blocks_avx`, `poly1305_blocks_avx2`, `poly1305_blocks_avx512`, `poly1305_emit_avx`, `poly1305_blocks_vpmadd52`, and `poly1305_emit_base2_44`; `poly1305_iteration` is the scalar multiply/reduce core reused by helper stubs.
- Configuration is driven by `$flavour`, `$output`, `$kernel`, `$win64`, and detected assembler/compiler AVX capability; non-kernel builds probe toolchain versions and route through `x86_64-xlate.pl`, while kernel builds assume full feature availability and rely on C-side dispatch.
- Integration points visible here are the exact context layouts for base-2^64, base-2^26, and base-2^44 states, and the runtime dispatch hooks written by `poly1305_init_x86_64` into caller-provided function pointers in non-kernel mode.
- Main risks are layout/ABI fragility, multiple radix representations that must stay synchronized with C wrappers, and very high maintenance cost: correctness depends on carry propagation, hand-written reductions, OS-specific unwind data, and exact CPU feature gating.
