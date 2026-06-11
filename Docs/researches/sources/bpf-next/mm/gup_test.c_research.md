# Research: sources/bpf-next/mm/gup_test.c

Source group: `group-003998-d2ae324aec4a`
Grouped report: `Docs/researches/groups/group-003998-d2ae324aec4a_research.md`

## `sources/bpf-next/mm/gup_test.c`
- Purpose: debugfs-backed test and benchmark harness for GUP/PUP APIs, including fast/basic modes, long-term pinning, and page dumping.
- Important symbols: `__gup_test_ioctl()` runs the benchmark loop and records `get_delta_usec` / `put_delta_usec`; `put_back_pages()` mirrors the acquisition mode (`put_page()` vs `unpin_user_pages()`); `verify_dma_pinned()` checks that pin APIs actually produce DMA-pinned folios; `pin_longterm_test_start/read/stop()` implement a persistent long-term pin scenario across ioctls.
- Dependencies/integration: uses `get_user_pages*()`, `pin_user_pages*()`, `unpin_user_pages()`, `folio_maybe_dma_pinned()`, `folio_is_longterm_pinnable()`, `dump_page()`, `kmap_local_page()`, and `debugfs_create_file_unsafe()`. ABI comes from `gup_test.h`.
- Integration role: this is MM self-test plumbing, not production data path code. It exercises both correctness properties and rough timing of GUP variants from userspace through a debugfs file.
- Risks: `gup->size` directly controls `kvcalloc()` size; long-term test state is global and singleton (`pin_longterm_test_pages`), so concurrent users serialize through one mutex and shared state; debugfs uses the unsafe creator; partial pin loops can stop early and leave `gup->size` rewritten to actual covered bytes rather than requested bytes.
- Study notes: the cleanup symmetry matters. Acquisition mode chosen in the `switch` must match `put_back_pages()`, and `DUMP_USER_PAGES_TEST` deliberately supports either `get_user_pages()` or `pin_user_pages()` via `GUP_TEST_FLAG_DUMP_PAGES_USE_PIN`.
