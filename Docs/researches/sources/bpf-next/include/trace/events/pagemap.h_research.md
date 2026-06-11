# Research: sources/bpf-next/include/trace/events/pagemap.h

Source group: `group-003858-9da4b32a80a5`
Grouped report: `Docs/researches/groups/group-003858-9da4b32a80a5_research.md`

## `sources/bpf-next/include/trace/events/pagemap.h`
Purpose: traces folio insertion into LRU lists and activation. Important symbols/configuration: local `PAGEMAP_*` bits plus `trace_pagemap_flags(folio)` compress anon/file, mapped, swapcache, swapbacked, mapped-to-disk, and private/buffer state into a compact pagemap-style flag word; `mm_lru_insertion` also records `enum lru_list`. Dependencies: `linux/tracepoint.h` and `linux/mm.h`. Integration role: provides page-cache/LRU state snapshots in a format resembling `page-types` output. Risks/study notes: the printed flag string is compact and order-sensitive, so user parsers may depend on its exact layout more than on the numeric `flags` field.
