# Research: sources/bpf-next/include/net/gre.h

Source group: `group-003833-7c582fba7fa4`
Grouped report: `Docs/researches/groups/group-003833-7c582fba7fa4_research.md`

## `sources/bpf-next/include/net/gre.h`
- Purpose: GRE wire-format definitions plus helper APIs for GRE protocol registration, parsing, and header construction.
- Important symbols: `gre_base_hdr`, `gre_full_hdr`, `gre_protocol`, `gre_calc_hlen()`, `gre_flags_to_tnl_flags()`, `gre_tnl_flags_to_gre_flags()`, and `gre_build_header()`.
- Dependencies/integration: bridges GRE flags with generic IP tunnel flag bitmaps; interacts with GSO/checksum state when building headers.
- Risks/study notes: `gre_build_header()` conditionally writes checksum/key/seq fields from the tail backward, so caller-provided `hdr_len` must exactly match selected flags; `netif_is_gretap()`/`netif_is_ip6gretap()` rely on string kinds.
