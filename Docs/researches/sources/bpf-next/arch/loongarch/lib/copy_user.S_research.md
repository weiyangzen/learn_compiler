# Research: sources/bpf-next/arch/loongarch/lib/copy_user.S

Source group: `group-000751-960c5461c459`
Grouped report: `Docs/researches/groups/group-000751-960c5461c459_research.md`

## `sources/bpf-next/arch/loongarch/lib/copy_user.S`
- Purpose: assembly implementation of `__copy_user`, again split into generic and fast UAL-enabled paths.
- Important symbols/config: `__copy_user_fast` aligns destination, bulk copies in 64/32/16/8-byte chunks, then handles sub-8-byte copies via a jump table; exception tables cover both loads and stores.
- Dependencies/integration: core uaccess primitive used by higher-level copy_to/from_user logic; exported symbol and residual-byte return convention match Linux expectations.
- Risks: optimized overlapping small-copy forms and fault-restart logic are easy to break; source and destination fault cases both map into fixups, so semantics around partially copied regions matter.
- Study notes: compare with `clear_user.S`; same structure, but large-path fixup recomputes remaining bytes from current destination pointer.
