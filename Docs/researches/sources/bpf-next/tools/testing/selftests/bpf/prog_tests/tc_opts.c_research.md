# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tc_opts.c

Source group: `group-004587-11f473f662c2`
Grouped report: `Docs/researches/groups/group-004587-11f473f662c2_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tc_opts.c`
- Purpose: validates the older FD-based `bpf_prog_attach_opts` / `bpf_prog_detach_opts` / `bpf_prog_query_opts` API for TCX attach points, mirroring many scenarios covered by `tc_links.c`.
- Important symbols/config: tests cover basic attach, ordered insertion, revision fencing, replace, invalid flag combinations, prepend/append defaults, device cleanup, mixed FD/link chains, demixed detach rules, detach by position, empty deletes, max-chain depth, and raw `BPF_PROG_QUERY` behavior via `union bpf_attr`.
- Dependencies: `test_tc_link.skel.h` for program FDs and BSS markers; `tc_helpers.h` for chain counting; direct `syscall(__NR_bpf, BPF_PROG_QUERY, ...)` checks kernel ABI beyond libbpf wrappers.
- Integration role: user-space ABI spec for non-link TCX management. It proves that the same ordering/revision model works through plain prog FD attach/detach calls and documents the exact error surface.
- Risks: very sensitive to kernel errno/revision semantics; uses shell `ip`/`ping`; mixing FD-based and link-based attachments makes cleanup ordering important.
- Study notes: this file is especially useful for studying the raw query ABI: double-query sizing pattern, `ENOSPC` on undersized arrays, revision monotonicity, and attach/detach positional flags.
