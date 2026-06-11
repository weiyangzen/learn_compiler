# Research: sources/bpf-next/drivers/zorro/names.c

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/drivers/zorro/names.c`
- Purpose: constructs manufacturer/product lookup tables from generated `devlist.h` and assigns human-readable names to `struct zorro_dev`.
- Dependencies/integration: multiple macro re-inclusions of `devlist.h` place strings and tables in `__initdata`, then `zorro_name_device()` decorates devices during early enumeration. Risks/study notes: product instances track a mutable `seen` count to append `(#n)` suffixes, so naming is order-dependent during probe.
