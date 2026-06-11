# Research: sources/bpf-next/mm/kasan/report_tags.c

Source group: `group-004002-acc9844e4789`
Grouped report: `Docs/researches/groups/group-004002-acc9844e4789_research.md`

## `sources/bpf-next/mm/kasan/report_tags.c`
- Purpose: common reporting logic for tag-based KASAN modes, mainly reconstructing probable alloc/free history from the tag-mode stack ring.
- Important symbols/config: external `stack_ring`, `get_common_bug_type()`, `kasan_complete_mode_report_info()`.
- Dependencies: `stack_ring` lifecycle from `tags.c`, atomic position counter, rwlock coordination, tag helpers `kasan_reset_tag()`/`get_tag()`.
- Integration role: fills `alloc_track`, `free_track`, and default `bug_type` for software/hardware tag modes when common report assembly calls mode completion.
- Risks: explicitly best-effort. Ring entries can be overwritten, reused object slots can alias by tag and size, and the first relevant free/alloc found biases classification toward UAF vs OOB.
- Study notes: matching key is untagged object pointer + access tag + cache object size. If no ring evidence is found, reporting falls back to generic “invalid-access” or overflow detection.
