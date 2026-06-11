# Research: sources/elfutils/tests/rerequest_tag.c

Source group: `group-004723-918a61f438c1`
Grouped report: `Docs/researches/groups/group-004723-918a61f438c1_research.md`

## `sources/elfutils/tests/rerequest_tag.c`
Purpose: regression test that requesting the same DIE twice preserves a zero tag result. Important symbols: `dwarf_offdie(dw, 11, &die_mem)` is called twice and `dwarf_tag(die) == 0` is asserted both times. Dependencies: `libdw`, `assert`. Integration role: likely guards against caching/state bugs around invalid or null-tag DIE materialization. Risks/study notes: completely fixture-specific because offset `11` is hardcoded; failures are assertion-only, so there is no contextual diagnostic.
