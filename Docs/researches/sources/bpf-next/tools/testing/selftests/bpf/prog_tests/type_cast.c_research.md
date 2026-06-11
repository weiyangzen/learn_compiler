# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/type_cast.c

Source group: `group-004589-eaeae8768df5`
Grouped report: `Docs/researches/groups/group-004589-eaeae8768df5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/type_cast.c`
- Purpose: checks typed kernel-context casting behavior for XDP and TC programs, plus negative verifier cases.
- Important symbols: `test_xdp()`, `test_tc()`, `test_negative()`, and negative program names `untrusted_ptr`, `kctx_u64`.
- Dependencies: `type_cast.skel.h`, `pkt_v4`, `bpf_prog_test_run_opts`.
- Integration role: validates both runtime field access results (`ifindex`, device name, skb lengths) and verifier rejection of unsafe casts.
- Risks: the XDP test assumes loopback naming (`"lo"`) and ifindex `1`, so it is intentionally tied to the synthetic test context.
- Study notes: the pattern of opening the same skeleton and selectively enabling one program via `bpf_program__set_autoload()` is the core mechanism.
