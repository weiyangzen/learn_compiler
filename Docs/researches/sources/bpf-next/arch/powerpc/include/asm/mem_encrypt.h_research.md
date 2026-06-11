# Research: sources/bpf-next/arch/powerpc/include/asm/mem_encrypt.h

Source group: `group-000813-7089b9bd6623`
Grouped report: `Docs/researches/groups/group-000813-7089b9bd6623_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/mem_encrypt.h`
Secure-memory helper header for PPC secure guests. It exposes `force_dma_unencrypted()` as `is_secure_guest()`, plus prototypes `set_memory_encrypted()` and `set_memory_decrypted()`. Dependencies are `asm/svm.h` and a secure-guest concept supplied elsewhere. Risk/study note: DMA policy is inverted compared with some other architectures; code using this helper should read it literally rather than assume x86-like SME semantics.
