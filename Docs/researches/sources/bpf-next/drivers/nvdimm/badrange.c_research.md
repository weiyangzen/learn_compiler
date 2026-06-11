# Research: sources/bpf-next/drivers/nvdimm/badrange.c

Source group: `group-002929-cea29a979795`
Grouped report: `Docs/researches/groups/group-002929-cea29a979795_research.md`

## `sources/bpf-next/drivers/nvdimm/badrange.c`
- **Purpose:** Tracks platform-reported bad physical address ranges and converts overlaps into per-namespace `badblocks` entries for pmem regions.
- **Important symbols/config:** `struct badrange` is list+spinlock based. `badrange_add()` inserts or updates ranges; `badrange_forget()` removes/adjusts/splits entries over a cleared interval; `nvdimm_badblocks_populate()` projects stored badranges onto a specific namespace `range`.
- **Dependencies:** Uses list/spinlock primitives, `struct badblocks`, libnvdimm region/bus helpers (`walk_to_nvdimm_bus`, `is_memory`), and `range` helpers. Internal headers `nd-core.h` / `nd.h` provide subsystem types and lock guards.
- **Integration role:** Core reliability plumbing. Platform error discovery can feed global bad SPA ranges into `badrange`; later, pmem namespace initialization converts relevant overlaps into sector-level media error markers.
- **Risks:** `add_badrange()` drops the spinlock to allocate and then resumes, so list state may change between allocation and insertion; the code handles duplicates after relock, but ordering/coalescing is intentionally weak. `badrange_forget()` uses `alloc_and_append_badrange_entry(..., GFP_NOWAIT)` when splitting and ignores allocation failure, so a middle-clear on low memory can silently lose part of the surviving range.
- **Study notes:** Separate the two phases: storage of raw SPA intervals (`badrange_*`) and translation to namespace-relative sectors (`badblocks_populate()`, `__add_badblock_range()`). The code explicitly tolerates overlapping / duplicate raw ranges and resolves them only at consumption time.
