# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpf_nf.c

Source group: `group-004578-bd51568a608a`
Grouped report: `Docs/researches/groups/group-004578-bd51568a608a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpf_nf.c`
- Purpose: tests BPF netfilter conntrack helpers in XDP and TC contexts, plus verifier rejections for invalid helper usage.
- Important symbols: `test_bpf_nf_ct()`, `test_bpf_nf_ct_fail()`, `test_bpf_nf_fail_tests[]`. The success path checks many errno/value fields in `bss`/`data`; the fail path matches verifier log substrings.
- Dependencies/config: requires `iptables-legacy`, local TCP server/client setup, `pkt_v4` test packet input, and skeletons `test_bpf_nf` and `test_bpf_nf_fail`.
- Integration role: validates helper behavior for lookup/allocation/insertion/status/timeout/NAT/zone operations and ensures incorrect helper sequencing or pointer usage is rejected at verification time.
- Risks/study notes: depends on external tool availability and real conntrack state. Like other verifier-log tests, error-message substrings are part of the expected ABI here.
