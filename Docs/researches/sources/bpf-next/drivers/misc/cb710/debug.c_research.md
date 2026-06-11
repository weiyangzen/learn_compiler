# Research: sources/bpf-next/drivers/misc/cb710/debug.c

Source group: `group-002302-83ac020a1d3f`
Grouped report: `Docs/researches/groups/group-002302-83ac020a1d3f_research.md`

## `sources/bpf-next/drivers/misc/cb710/debug.c`
- Purpose: Optional register-dump utilities for CB710.
- Important symbols/config:
  - Macro-generated readers/dumpers for 8/16/32-bit register views.
  - `allow[]` masks which register bytes are safe/meaningful to read.
  - `cb710_dump_regs()` chooses dump width(s) and block selection.
- Dependencies/integration:
  - Built only with `CONFIG_CB710_DEBUG`; exported `cb710_dump_regs` can be called by sibling code.
- Risks:
  - Debug output assumes the allow-mask is accurate; reading disallowed registers is intentionally avoided.
- Study notes: Useful for reverse engineering register layout; not part of normal runtime.
