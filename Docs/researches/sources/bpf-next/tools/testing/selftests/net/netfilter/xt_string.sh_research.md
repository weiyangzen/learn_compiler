# Research: sources/bpf-next/tools/testing/selftests/net/netfilter/xt_string.sh

Source group: `group-004650-2d7415ce34d6`
Grouped report: `Docs/researches/groups/group-004650-2d7415ce34d6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netfilter/xt_string.sh`
- Purpose: tests iptables `xt_string` match window semantics (`--from`, `--to`) and fragment-spanning behavior for `bm` vs `kmp`.
- Important symbols/configuration: namespace-local dummy device `d0`; pattern `"foo bar baz"` with `patlen=11`; helper functions `add_rule`, `showrules`, `zerorules`, `countrule`, `send`; installs four OUTPUT rules with different algorithms/windows.
- Dependencies: `lib.sh`, `iptables`, `socat`, `ip netns`.
- Integration role: focused behavioral regression test for string matching offsets in fragmented UDP output.
- Risks: parses `iptables -v -S` counters textually; packet construction depends on manually padding payload relative to `hdrlen=$((20+8))`; failures decrement `rc` below zero rather than setting a fixed positive error.
- Study notes: the `1495` case is the interesting one: only KMP with a sufficient `--to` should match across fragments.
