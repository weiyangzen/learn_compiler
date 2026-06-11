# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tc_bpf.c

Source group: `group-004587-11f473f662c2`
Grouped report: `Docs/researches/groups/group-004587-11f473f662c2_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tc_bpf.c`
- Purpose: negative and positive coverage for classic libbpf TC hook/filter APIs: `bpf_tc_hook_create/destroy`, `bpf_tc_attach/detach/query`, and capability-limited load behavior.
- Important symbols: `LO_IFINDEX` hardcodes loopback; `TEST_DECLARE_OPTS()` builds many malformed `bpf_tc_opts` variants; `test_tc_bpf_basic()` validates attach, replace, query, detach; `test_tc_bpf_api()` exhaustively checks `-EINVAL`/`-EOPNOTSUPP` paths.
- Dependencies: `test_progs.h` assertions, `linux/pkt_cls.h` TC handles, `cap_helpers.h` capability toggling, `test_tc_bpf.skel.h` for `cls` program FD.
- Integration role: user-space contract test for classic TC classifier attach semantics, including auto-filled `prog_id`, replace mode, hook validation, and non-root capability combinations.
- Risks: assumes loopback ifindex `1`; expected errno values are kernel-behavior-sensitive; tests mutate effective caps and require cleanup discipline.
- Study notes: this file is about API semantics, not packet behavior; the only BPF-side requirement visible here is that `skel->progs.cls` loads successfully.
