# Research: sources/bpf-next/samples/bpf/xdp_sample.bpf.h

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/xdp_sample.bpf.h`
- Purpose: shared BPF-side header for XDP sample programs, providing map typedefs, relaxed read/write helpers, shared includes, and small packet utilities.
- Key pieces: `array_map` typedef standardizes mmappable array maps of `struct datarec`; `READ_ONCE`, `WRITE_ONCE`, `NO_TEAR_ADD`, and `NO_TEAR_INC` are recreated locally to avoid header conflicts with `vmlinux.h`; `swap_src_dst_mac()` offers a small Ethernet helper.
- Integration/risk/study notes: included by `xdp_sample.bpf.c` and XDP dataplane samples like `xdp_router_ipv4.bpf.c`; it hard-codes errno values needed inside BPF C; the relaxed update helpers assume no harmful write concurrency on the same field, which is acceptable for many per-CPU stats paths but should not be generalized blindly.
