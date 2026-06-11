# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_context_test_run.c

Source group: `group-004590-e88cb5a2d521`
Grouped report: `Docs/researches/groups/group-004590-e88cb5a2d521_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_context_test_run.c`
- Purpose: validates `bpf_prog_test_run` context rules for XDP and then exercises metadata/dynptr semantics on live veth and tuntap ingress paths.
- Important symbols/config: `test_xdp_context_error()` centralizes invalid-context assertions; `test_xdp_context_test_run()` checks `xdp_md` structural constraints (`data_meta`, queue indices, egress, max metadata length); later helpers build veth/tap/dummy setups and attach XDP+TC programs from `test_xdp_meta.skel`.
- Dependencies/integration: uses `test_xdp_context_test_run.skel.h`, `test_xdp_meta.skel.h`, namespace helpers, tuntap helpers, TC attach APIs, and `bpf_prog_stream_read()` for dumping error output from stream-enabled BPF programs.
- Risks/study notes: this file mixes pure API validation with live-packet integration testing; the mirrored tuntap tests are especially useful for studying metadata survival across clone/mirred and helper-induced headroom changes.
