# Research: sources/bpf-next/arch/powerpc/crypto/aesp8-ppc.h

Source group: `group-000810-e75e84fb258d`
Grouped report: `Docs/researches/groups/group-000810-e75e84fb258d_research.md`

## `sources/bpf-next/arch/powerpc/crypto/aesp8-ppc.h`
Purpose: Minimal declaration header for Power8 AES skcipher algorithm descriptors.

Important symbols/configuration: Externs `p8_aes_cbc_alg`, `p8_aes_ctr_alg`, `p8_aes_xts_alg`.

Dependencies: `linux/types.h`, `crypto/aes.h`, and the Linux crypto API type `struct skcipher_alg`.

Integration role: Shared interface between AES implementation units and the registration module in `vmx.c`.

Risks: No feature guards here; consumers must ensure the backing objects are linked only when VMX/vec crypto support is present.

Study notes: This file is purely linkage glue.
