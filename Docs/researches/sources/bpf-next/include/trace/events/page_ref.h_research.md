# Research: sources/bpf-next/include/trace/events/page_ref.h

Source group: `group-003858-9da4b32a80a5`
Grouped report: `Docs/researches/groups/group-003858-9da4b32a80a5_research.md`

## `sources/bpf-next/include/trace/events/page_ref.h`
Purpose: traces page reference-count modifications and test/freeze operations through reusable event classes. Important symbols/configuration: `page_ref_mod_template` and `page_ref_mod_and_test_template` emit PFN, raw page flags, refcount, mapcount, mapping, pageblock migratetype, delta value, and optional return result; concrete events include `page_ref_set`, `page_ref_mod`, `page_ref_mod_and_test`, `page_ref_mod_unless`, `page_ref_freeze`, and `page_ref_unfreeze`. Dependencies: `linux/page_ref.h`, `linux/tracepoint.h`, `trace/events/mmflags.h`, page helpers like `page_to_pfn()` and `get_pageblock_migratetype()`. Integration role: common low-level trace surface for page lifetime debugging. Risks/study notes: this is tightly coupled to `struct page` internals and page-flag formatting, so field changes are highly ABI/tooling-visible.
