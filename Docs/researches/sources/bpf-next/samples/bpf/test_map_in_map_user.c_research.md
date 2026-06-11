# Research: sources/bpf-next/samples/bpf/test_map_in_map_user.c

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/test_map_in_map_user.c`
- Purpose: userspace driver for the map-in-map sample, populating inner and outer maps, attaching the tracing program, triggering the synthetic connect path, and validating both result maps.
- Key pieces: `populate_map()` inserts a random `port_key` into `PORT_A`, `PORT_H`, and each outer map, then `check_map_id()` verifies inner-map IDs are what outer lookups expose; `test_map_in_map()` crafts an IPv6 sockaddr carrying the test selector in `s6_addr16[7]`.
- Integration/risk/study notes: expects `argv[0].bpf.o` and a program named `trace_sys_connect`; intentionally uses `connect(-1, ...)` so the syscall fails with `EBADF` after the BPF program has already run; success criteria are purely the contents of `reg_result_h` and `inline_result_h`.
