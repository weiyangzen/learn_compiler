# Research: sources/bpf-next/arch/mips/include/asm/sibyte/sb1250_defs.h

Source group: `group-000783-9906947efe4a`
Grouped report: `Docs/researches/groups/group-000783-9906947efe4a_research.md`

## `sources/bpf-next/arch/mips/include/asm/sibyte/sb1250_defs.h`
- Purpose: foundational bitfield, feature-gating, and CSR-access macro layer used by nearly every other SiByte header.
- Important symbols: `SIBYTE_HDR_FMASK_*`, `SIBYTE_HDR_FEATURE*` predicates, naming-convention comments, `_SB_MAKE64/_SB_MAKEMASK/_SB_MAKEVALUE/_SB_GETVALUE`, and `SBWRITECSR/SBREADCSR`.
- Dependencies: assumes ANSI C89 preprocessing and 64-bit integer support; CSR access additionally assumes `__mips64` and `PHYS_TO_K1`.
- Integration role: normalizes chip/pass conditional compilation and register field construction across SB1250/112x/1480 families.
- Risks/study notes: `_SB_MAKEMASK(v, n)` computes `(1 << v) - 1`, which is undefined for `v == 64`; several downstream headers request 64-bit-wide masks, so this macro family is a systemic sharp edge.
