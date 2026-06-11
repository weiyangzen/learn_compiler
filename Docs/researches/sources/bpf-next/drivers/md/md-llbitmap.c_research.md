# Research: sources/bpf-next/drivers/md/md-llbitmap.c

Source group: `group-002093-c94e980112c2`
Grouped report: `Docs/researches/groups/group-002093-c94e980112c2_research.md`

## `sources/bpf-next/drivers/md/md-llbitmap.c`
- Purpose: newer lockless-ish bitmap implementation for MD. It replaces classic counters with a byte-per-chunk state machine and page-level barriers to reduce fast-path contention.
- Important symbols:
  - `enum llbitmap_state`: `BitUnwritten`, `BitClean`, `BitDirty`, `BitNeedSync`, `BitSyncing`, plus unwritten/parity-prebuild states.
  - `enum llbitmap_action`: state transitions triggered by writes, resync, reload, daemon, discard, stale handling, and proactive sync.
  - `struct llbitmap_page_ctl`: per-page control with bitmap state bytes, dirty-block map, expiration, waitqueue, and `percpu_ref active`.
  - `state_machine[][]`: the explicit transition table; this is the implementation’s core logic.
  - `llbitmap_state_machine()`, `llbitmap_raise_barrier()/release_barrier()`, `md_llbitmap_daemon_fn()`, `llbitmap_unplug()`, `llbitmap_skip_sync_blocks()`.
- Configuration and constraints:
  - Registered only when `CONFIG_MD_LLBITMAP` is enabled.
  - Requires persistent internal metadata; explicitly rejects bitmap files, external metadata, dm-raid, and journaled arrays.
  - Uses on-disk superblock version `BITMAP_MAJOR_LOCKLESS`.
- Dependencies:
  - MD core and bitmap ABI from `md.h` / `md-bitmap.h`.
  - Workqueues, timers, page IO, `percpu_ref`, and block zeroout helpers.
- Integration role:
  - Registers `llbitmap_ops` as another `MD_BITMAP` submodule.
  - Optimizes IO-path dirty marking, especially for repeated writes to the same logical-block-sized subpage.
  - Adds RAID456-specific behavior: lazy initial parity recovery and sysfs-triggered proactive sync for unwritten areas.
- Risks:
  - Correctness depends on the state table and the degraded-array special cases inside `llbitmap_state_machine()`.
  - `llbitmap_resize()` only adjusts geometry fields; it does not rebuild cached pages in this file.
  - Barrier suspend/resume and dirty-page expiry are timing-sensitive; daemon timeouts can defer cleanup.
  - Initial zeroout path for RAID456 can be expensive and fails the “clean unwritten” optimization if any device rejects it.
- Study notes:
  - Start with the big state-machine comment, then verify it against `state_machine[][]`.
  - Distinguish normal dirty/recovery states from the unwritten-parity states: `BitNeedSyncUnwritten`, `BitSyncingUnwritten`, `BitCleanUnwritten`.
  - Compare this file with `md-bitmap.c`: same `bitmap_operations` contract, very different internal model.
