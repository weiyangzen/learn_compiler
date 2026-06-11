# Research: sources/bpf-next/drivers/android/dbitmap.h

Source group: `group-001040-f03b16f188da`
Grouped report: `Docs/researches/groups/group-001040-f03b16f188da_research.md`

## `sources/bpf-next/drivers/android/dbitmap.h`
- **Purpose:** Small dynamic bitmap helper used by binder to allocate the smallest available descriptor ID efficiently.
- **Important symbols/config:** `struct dbitmap`, `dbitmap_init/free`, `dbitmap_grow/shrink`, `dbitmap_acquire_next_zero_bit`, `NBITS_MIN`.
- **Dependencies:** Linux bitmap helpers and allocator APIs.
- **Integration role:** Optimizes binder ref descriptor allocation while allowing lock-drop-and-retry resize workflows.
- **Risks:** This API intentionally does not synchronize access; callers must serialize externally. Grow/shrink helpers accept possibly stale preallocated buffers and revalidate before commit.
- **Study notes:** The fallback behavior is notable: failed grow can disable the dbitmap entirely, forcing callers onto slower lookup paths.
