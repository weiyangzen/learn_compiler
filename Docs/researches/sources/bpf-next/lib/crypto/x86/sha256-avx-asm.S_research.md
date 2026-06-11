# Research: sources/bpf-next/lib/crypto/x86/sha256-avx-asm.S

Source group: `group-003967-6d218fc5f2ce`
Grouped report: `Docs/researches/groups/group-003967-6d218fc5f2ce_research.md`

## `sources/bpf-next/lib/crypto/x86/sha256-avx-asm.S`
- AVX1 SHA-256 transform that processes one message block at a time while vectorizing the message schedule in 4-word chunks.
- `FOUR_ROUNDS_AND_SCHED` fuses four scalar rounds with computation of `s0`, `s1`, and the next `W` words using `vpalignr`, `vpsrld`, `vpslld`, `vpshufb`, and shuffle masks `_SHUF_00BA` / `_SHUF_DC00`; `DO_ROUND` handles the last 16 rounds after scheduling is complete.
- Public entrypoint is `sha256_transform_avx`; it loads initial state words into GPRs, stores `W+K` vectors on the stack, iterates over all 64 rounds, and feeds the result back into the context.
- Integration role is straightforward backend use from `sha256.h`; the caller owns CPU/FPU gating, while this file owns only compression of complete blocks.
- Risks/study notes: the mixed scalar/vector design is dense and register-heavy, uses symbolic register rotation macros extensively, and depends on stack-resident transfer buffers `_XFER` matching round ordering exactly.
