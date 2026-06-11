# Research: sources/bpf-next/lib/crypto/x86/sha256-ssse3-asm.S

Source group: `group-003967-6d218fc5f2ce`
Grouped report: `Docs/researches/groups/group-003967-6d218fc5f2ce_research.md`

## `sources/bpf-next/lib/crypto/x86/sha256-ssse3-asm.S`
- SSSE3 SHA-256 backend, conceptually parallel to the AVX version but using SSE/SSSE3 instructions only and processing one block at a time.
- `FOUR_ROUNDS_AND_SCHED` computes four rounds plus message-schedule updates with `palignr`, `pshufb`, `pslld`, `psrld`, and lane-shuffle masks; `DO_ROUND` finishes the trailing rounds once scheduling is complete.
- The public symbol is `sha256_transform_ssse3`; it keeps the current digest in GPRs, stores `W+K` on the stack, and iterates over message blocks until `INP_END`.
- Integration role is the fallback SIMD backend for `sha256.h` when AVX-class features are unavailable but SSSE3 exists.
- Risks are similar to the AVX file: dense scalar/vector interleaving, manual rotation macros, and hidden coupling between shuffle masks, schedule ordering, and stack buffer layout.
