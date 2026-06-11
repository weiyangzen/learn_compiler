# Research: sources/bpf-next/arch/powerpc/include/asm/book3s/64/hash-pkey.h

Source group: `group-000810-e75e84fb258d`
Grouped report: `Docs/researches/groups/group-000810-e75e84fb258d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/book3s/64/hash-pkey.h`
Purpose: Hash-MMU protection-key bit translation helpers.

Important symbols/configuration: `HASH_DEFAULT_KERNEL_KEY`; `hash__vmflag_to_pte_pkey_bits`, `pte_to_hpte_pkey_bits`, `hash__pte_to_pkey_bits`.

Dependencies: VM flag bits, hash PTE bit placement macros, MMU feature checks for KUAP/KUEP.

Integration role: Maps Linux VM/pte key representation into hash HPTE key bits, including default kernel-key substitution when KUAP/KUEP are active.

Risks: Kernel-key fallback is feature-sensitive; wrong translation would create silent access-control faults rather than obvious build failures.

Study notes: Small but security-relevant.
