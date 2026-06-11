# Research: sources/bpf-next/arch/powerpc/include/asm/book3s/32/mmu-hash.h

Source group: `group-000810-e75e84fb258d`
Grouped report: `Docs/researches/groups/group-000810-e75e84fb258d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/book3s/32/mmu-hash.h`
Purpose: Definitions for 32-bit Book3S hash-MMU operation, including BAT encodings, segment-register bits, page table/hash structures, and user-segment update helpers.

Important symbols/configuration: BAT block size/protection macros; `BAT_PHYS_ADDR`/`PHYS_BAT_ADDR`; segment bits `SR_NX/SR_KP/SR_KS`; `struct hash_pte`; `mm_context_t`; `CTX_TO_VSID`; inline `update_user_segment(s)` and assembly macros for bulk segment writes.

Dependencies: Config-sensitive physical address width and MMU features; assembly side consumes generated offsets/macros.

Integration role: Core ABI/spec header for 32-bit hash translation, segment mapping, and BAT management.

Risks: VSID and BAT encoding must exactly match hardware hash functions. User segment update helpers depend on `TASK_SIZE` alignment and MMU feature checks.

Study notes: This file mixes architectural constants with both C and assembler helper paths.
