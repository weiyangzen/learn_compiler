# Research: sources/bpf-next/arch/powerpc/include/asm/book3s/64/pkeys.h

Source group: `group-000810-e75e84fb258d`
Grouped report: `Docs/researches/groups/group-000810-e75e84fb258d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/book3s/64/pkeys.h`
Purpose: Thin public wrapper for Book3S/64 protection-key helpers.

Important symbols/configuration: `vmflag_to_pte_pkey_bits()`, `pte_to_pkey_bits()`; both refuse radix mode via `BUG()`.

Dependencies: `hash-pkey.h`, MMU feature detection.

Integration role: Public interface for memkey-related code to translate VM flags/PTEs on hash systems.

Risks: Radix unsupported here; callers must not invoke these in radix mode.

Study notes: Mostly policy wrapper around `hash-pkey.h`.
