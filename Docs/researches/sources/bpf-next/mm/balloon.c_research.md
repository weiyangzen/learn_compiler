# Research: sources/bpf-next/mm/balloon.c

Source group: `group-003994-ec6b14c4742b`
Grouped report: `Docs/researches/groups/group-003994-ec6b14c4742b_research.md`

## `sources/bpf-next/mm/balloon.c`
- Purpose: common kernel support for memory balloon drivers, including optional migration of ballooned pages.
- Important symbols: `balloon_page_alloc()`, `balloon_page_enqueue()`, `balloon_page_dequeue()`, list-based batch helpers `balloon_page_list_enqueue()/dequeue()`, and internal helpers `balloon_page_insert()` / `balloon_page_finalize()`. Under `CONFIG_BALLOON_MIGRATION`, movable-page callbacks are `balloon_page_isolate()`, `balloon_page_putback()`, and `balloon_page_migrate()`.
- Configuration/dependencies: `CONFIG_BALLOON_MIGRATION` changes allocation GFP mask to movable highmem, marks pages with movable ops/private balloon pointer, registers `balloon_mops` via `core_initcall(balloon_init)`, and tracks `isolated_pages`.
- Integration role: shared backend for balloon drivers to remove/add guest pages while keeping VM accounting and migration semantics correct.
- Risks: global `balloon_pages_lock` serializes all balloon devices, and comments note the code does not expect many devices. Dequeue can return `NULL` temporarily due to compaction isolation; if both list and `isolated_pages` are empty when pages are expected, it calls `BUG()`. Migration path must keep managed page counts consistent across zones.
- Study notes: the key conceptual model is “inflated pages are offline pages tracked on a balloon-owned list”. Migration support works by temporarily isolating such pages and handing replacement pages back into the balloon list.
