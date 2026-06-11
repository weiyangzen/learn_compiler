# Research: sources/bpf-next/mm/page_poison.c

Source group: `group-004014-8806461145c3`
Grouped report: `Docs/researches/groups/group-004014-8806461145c3_research.md`

## `sources/bpf-next/mm/page_poison.c`
- **Purpose:** Implements page poisoning for freed buddy pages and validation when pages are reused.
- **Important symbols/config:** `early_param("page_poison", ...)` controls `_page_poisoning_enabled_early`; `_page_poisoning_enabled` is a static key export; `__kernel_poison_pages()` fills freed pages with `PAGE_POISON`; `__kernel_unpoison_pages()` checks for corruption via `check_poison_mem()`.
- **Dependencies:** Uses `kmap_local_page()`, KASAN enable/disable hooks, `memchr_inv()`, rate-limited logging, hex dumps, and `dump_page()`.
- **Integration role:** Supplies the debug-pagealloc fallback behavior when `CONFIG_ARCH_SUPPORTS_DEBUG_PAGEALLOC` is absent, and generally gives allocator-time corruption detection.
- **Risks:** Full-page scans are expensive; only single-bit flips get a distinct message, everything else is generic corruption; KASAN must be temporarily disabled because the page is logically free but still temporarily mapped for checking/filling.
- **Study notes:** There is no metadata bit tracking whether a page was poisoned; the design assumes every freed buddy page is poisoned, so every unpoison path always validates.
