# Research: sources/bpf-next/samples/bpf/test_map_in_map.bpf.c

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/test_map_in_map.bpf.c`
- Purpose: ksyscall tracing sample that validates map-in-map usage for array-of-maps and hash-of-maps, including direct register-based lookups and inline typed inner-map access.
- Key pieces: inner maps `port_a` and `port_h`; result maps `reg_result_h` and `inline_result_h`; outer maps `a_of_port_a`, `h_of_port_a`, and `h_of_port_h`; `trace_sys_connect` decodes a special IPv6 destination pattern (`dead:beef::...`) to choose the test case and then performs outer lookup followed by inner lookup.
- Integration/risk/study notes: depends on CO-RE/libbpf style map definitions and a user driver that populates the maps then triggers `connect()`; the inline helpers deliberately check `inner_map == &port_a` / `&port_h`, so they are testing typed inline access rules rather than only functional lookup; only three test-case IDs are accepted.
