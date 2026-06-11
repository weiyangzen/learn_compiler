# Research: sources/bpf-next/include/linux/highmem.h

Source group: `group-003761-805f7e474c15`
Grouped report: `Docs/researches/groups/group-003761-805f7e474c15_research.md`

## `sources/bpf-next/include/linux/highmem.h`
- Purpose: documented public highmem API wrapper plus generic helpers for clearing/copying/memcpying pages and folios through temporary mappings.
- Important symbols: API docs for `kmap`, `kunmap`, `kmap_local_page`, `kmap_local_folio`, `kmap_atomic`; generic helpers like `clear_user_highpage(s)`, `copy_user_highpage`, `copy_highpage`, `memcpy_page/folio`, `memset_page`, `memcpy_to/from_page/folio`, `folio_zero_*`, and `folio_release_kmap`.
- Dependencies/integration: includes MM/cacheflush/KMSAN/uaccess/hardirq and `highmem-internal.h`; used broadly by MM and filesystems to safely manipulate pages regardless of highmem configuration.
- Risks: many helpers assume offsets/ranges validated with `VM_BUG_ON`; some flush dcache, some do not; large folio support on partial-kmap/highmem paths requires chunked loops and careful offset math.
- Study notes: this header is valuable because it documents intended usage patterns, especially why `kmap_atomic()` is deprecated and how highmem-safe folio/page copy helpers are composed from `kmap_local_*()`.
