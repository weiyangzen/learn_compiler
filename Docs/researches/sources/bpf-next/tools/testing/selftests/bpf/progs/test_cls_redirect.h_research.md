# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_cls_redirect.h

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_cls_redirect.h`
Shared header for the redirect classifier. It defines packed GRE/GUE/UNIGUE encapsulation structs (`gre_base_hdr`, `guehdr`, `unigue`, `encap_gre_t`, `encap_headers_t`) and restores plain `offsetof` for old-clang compatibility; these layouts are ABI-critical to both redirect implementations.
