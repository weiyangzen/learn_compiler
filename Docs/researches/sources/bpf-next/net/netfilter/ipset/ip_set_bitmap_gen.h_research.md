# Research: sources/bpf-next/net/netfilter/ipset/ip_set_bitmap_gen.h

Source group: `group-004103-4efeeab46bdd`
Grouped report: `Docs/researches/groups/group-004103-4efeeab46bdd_research.md`

## `sources/bpf-next/net/netfilter/ipset/ip_set_bitmap_gen.h`
- Purpose: generic template for bitmap-based `ipset` variants, instantiated by defining `MTYPE` and a small set of type-specific hooks.
- Important symbols:
  - Generic ADT path: `mtype_test()`, `mtype_add()`, `mtype_del()`, `mtype_list()`, `mtype_head()`.
  - Lifecycle: `mtype_gc_init()`, `mtype_gc()`, `mtype_cancel_gc()`, `mtype_destroy()`, `mtype_flush()`.
  - Extension handling: `get_ext()`, `mtype_ext_cleanup()`, `ip_set_match_extensions()`, `ip_set_put_extensions()`.
  - Exported variant table: `static const struct ip_set_type_variant mtype`.
- Dependencies/integration:
  - Relies on per-type callbacks/macros like `mtype_do_add`, `mtype_do_del`, `mtype_do_list`, `mtype_same_set`, `mtype_kadt`, `mtype_uadt`.
  - Integrates tightly with `ip_set_core.c` extension machinery for timeout/counter/comment/skbinfo storage.
- Risks/constraints:
  - Timeout support is split by `IP_SET_BITMAP_STORED_TIMEOUT`; `bitmap:ip,mac` uses a different timeout storage model than plain bitmaps.
  - GC runs under `set->lock` and scans all elements, so large bitmaps may have periodic O(n) maintenance cost.
  - Correctness depends on per-type `id` mapping and `members` bitmap consistency.
- Study notes: this header is the reusable behavioral core for all bitmap set types; read it once, then each concrete `.c` file mainly supplies element encoding and parser logic.
