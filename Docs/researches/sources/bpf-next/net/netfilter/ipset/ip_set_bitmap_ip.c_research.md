# Research: sources/bpf-next/net/netfilter/ipset/ip_set_bitmap_ip.c

Source group: `group-004103-4efeeab46bdd`
Grouped report: `Docs/researches/groups/group-004103-4efeeab46bdd_research.md`

## `sources/bpf-next/net/netfilter/ipset/ip_set_bitmap_ip.c`
- Purpose: implements `bitmap:ip`, a fixed-range IPv4 bitmap set with optional netmask aggregation and extensions.
- Important symbols/configuration:
  - `struct bitmap_ip` stores `members`, range bounds, element count, host grouping (`hosts`), `netmask`, and extension area.
  - Address mapping: `ip_to_id()`, `range_to_mask()`.
  - Userspace/kernel ADT entry points: `bitmap_ip_kadt()` and `bitmap_ip_uadt()`.
  - Creation path: `bitmap_ip_create()` computes range, validates CIDR/netmask, sizes extension storage, and optionally starts GC.
  - Type registration: `bitmap_ip_type`, revisions 0..3.
- Dependencies/integration:
  - Instantiates `ip_set_bitmap_gen.h` via `#define MTYPE bitmap_ip`.
  - Consumes helpers from `ip_set_core` (`ip_set_elem_len`, `ip_set_get_extensions`, timeout helpers).
  - Exposed to module autoload as `MODULE_ALIAS("ip_set_bitmap:ip")`.
- Risks/constraints:
  - IPv4 only (`family = NFPROTO_IPV4`).
  - Range sizing is bounded by `IPSET_BITMAP_MAX_RANGE + 1`; large CIDR/netmask combinations are rejected.
  - `netmask` can collapse multiple IPs into one logical element via `hosts`, so membership semantics are subnet-based, not always per-host.
- Study notes: the interesting part is create-time range math; runtime membership is just bitmap indexing plus generic extension logic.
