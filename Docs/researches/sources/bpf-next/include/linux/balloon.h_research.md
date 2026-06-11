# Research: sources/bpf-next/include/linux/balloon.h

Source group: `group-003744-8c3cf0fbc314`
Grouped report: `Docs/researches/groups/group-003744-8c3cf0fbc314_research.md`

## `sources/bpf-next/include/linux/balloon.h`
- Purpose: common interface for memory balloon drivers, including movable-page migration support.
- Important symbols: `struct balloon_dev_info` tracks inflated pages, isolated-page count, migration callback, and whether managed page counts should be adjusted; helpers for page alloc/enqueue/dequeue and list enqueue/dequeue; `balloon_devinfo_init`.
- Dependencies: page/migration/GFP/list infrastructure.
- Integration role: virtualization balloon drivers use this shared framework so ballooned pages can participate in the kernel movable-page migration path.
- Risks: the file-level comment is the critical contract: `page->private` and balloon list membership must be manipulated under `balloon_pages_lock` to avoid races with compaction/isolation. Violating that makes migration unsafe.
- Study notes: this header is more about invariants than API surface. The two rules in the comment are the real design center.
