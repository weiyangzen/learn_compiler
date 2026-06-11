# Research: sources/bpf-next/arch/mips/lib/bitops.c

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/lib/bitops.c`
Purpose: fallback MIPS atomic-ish bit operations implemented by local IRQ masking.

Important symbols/configuration: `__mips_set_bit`, `__mips_clear_bit`, `__mips_change_bit`, and `__mips_test_and_*` variants; `__mips_xor_is_negative_byte()` returns previous sign bit of byte 0x80 after XOR.

Dependencies/integration: exported symbols back generic bitops when no LL/SC or better primitive is available.

Risks: atomicity is only local-CPU via `raw_local_irq_save`; not SMP-safe against concurrent memory access from other CPUs without stronger guarantees elsewhere.

Study notes: these are fallback primitives, not the preferred fast path.
