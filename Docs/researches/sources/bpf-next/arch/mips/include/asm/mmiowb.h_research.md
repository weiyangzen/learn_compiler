# Research: sources/bpf-next/arch/mips/include/asm/mmiowb.h

Source group: `group-000776-f21a814196cb`
Grouped report: `Docs/researches/groups/group-000776-f21a814196cb_research.md`

## `sources/bpf-next/arch/mips/include/asm/mmiowb.h`
Purpose: MIPS MMIO write barrier definition.

Important symbols/configuration:
- `mmiowb()` is defined as `wmb()`.
- Includes `<asm/barrier.h>` and then `<asm-generic/mmiowb.h>`.

Dependencies:
- Depends on the MIPS write-memory-barrier implementation in `asm/barrier.h`.

Integration role:
- Provides the arch override for drivers or locking paths that require MMIO ordering semantics.

Risks:
- Semantics are only as strong as `wmb()` on this architecture; callers expecting something more device-specific need to verify that assumption elsewhere.

Study notes:
- This file is intentionally tiny; the main question is whether MIPS equates MMIO ordering with the generic write barrier.
