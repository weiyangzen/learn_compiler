# Research: sources/bpf-next/drivers/misc/lkdtm/rodata.c

Source group: `group-002306-21150615134c`
Grouped report: `Docs/researches/groups/group-002306-21150615134c_research.md`

## `sources/bpf-next/drivers/misc/lkdtm/rodata.c`
- Purpose: provides a function intended to live in `.rodata` via build-time objcopy/link handling so permission tests can attempt execution from read-only data.
- Important symbols/config: single `noinstr` function `lkdtm_rodata_do_nothing()`.
- Dependencies: placement is external to this file; the behavior is only meaningful together with `perms.c`.
- Integration role: target for `EXEC_RODATA` in the permissions suite.
- Risks: this file alone does not guarantee placement; actual non-executable `.rodata` validation depends on external build/link rules not shown here.
- Study notes: the body is intentionally empty to provide a minimal cross-architecture “return” sequence.
