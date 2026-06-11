# Research: sources/binutils-gdb/gas/config/tc-dlx.h

Source group: `group-000180-4fc1be20d1b3`
Grouped report: `Docs/researches/groups/group-000180-4fc1be20d1b3_research.md`

## `sources/binutils-gdb/gas/config/tc-dlx.h`
- Purpose: DLX target configuration and fixup wiring.
- Important symbols/config: `TC_DLX`, big-endian ELF32 DLX, `LEX_DOLLAR LEX_NAME`, `TC_FIX_TYPE bit_fixS *`, `ZERO_BASED_SEGMENTS`, `LOCAL_LABELS_FB`, `LOCAL_LABELS_DOLLAR 0`.
- Integration role: redirects pseudo-op insertion, unrecognized `$N:` line handling, and fix adjustability; disables target relax/convert-frag by making them fatal; exposes bit-fix storage via `tc_fix_data`.
- Risks/study notes: the backend depends on `bit_fixS` side data for field-oriented reloc patching; zero-based segments and disabled dollar-local-label mode are target-specific parsing choices worth remembering.
