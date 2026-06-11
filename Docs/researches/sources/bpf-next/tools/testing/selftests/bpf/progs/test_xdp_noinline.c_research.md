# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_noinline.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_noinline.c`
- Purpose/integration: large noinline XDP load-balancer program that stresses code generation, verifier interprocedural analysis, map access, and encapsulation paths.
- Key symbols/deps/risks: custom `jhash` implementation, many structs (`packet_description`, `vip_definition`, `real_definition`, etc.), maps `vip_map`, `lru_cache`, `ch_rings`, `reals`, `stats`, `ctl_array`, and the pipeline `process_l3_headers_*` -> `parse_*` -> `process_packet` -> `encap_v4/v6`. Comments explicitly note compiler-optimization hazards; many flag bits are magic rather than named enums, so reading this file requires tracing bit semantics from use sites.
