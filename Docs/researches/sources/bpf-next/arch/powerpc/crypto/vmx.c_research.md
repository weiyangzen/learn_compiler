# Research: sources/bpf-next/arch/powerpc/crypto/vmx.c

Source group: `group-000810-e75e84fb258d`
Grouped report: `Docs/researches/groups/group-000810-e75e84fb258d_research.md`

## `sources/bpf-next/arch/powerpc/crypto/vmx.c`
Purpose: Module init/exit wrapper registering Power8 AES VMX skcipher algorithms.

Important symbols/configuration: `p8_init()`, `p8_exit()`, `module_cpu_feature_match(PPC_MODULE_FEATURE_VEC_CRYPTO, p8_init)`.

Dependencies: Linux crypto registration APIs, CPU feature matching, and the three `p8_aes_*_alg` objects from `aesp8-ppc.h`.

Integration role: Runtime gating and lifecycle management for the Power8 vector-crypto AES module.

Risks: Registration order matters; unwind paths correctly mirror partial registration, but any future added algorithm must extend both init and exit paths consistently.

Study notes: This file does not implement crypto; it only publishes already-defined algorithms when hardware advertises vec-crypto.
