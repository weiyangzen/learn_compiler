# Research: sources/bpf-next/tools/testing/selftests/net/netfilter/nft_fib.sh

Source group: `group-004649-a45fc45296de`
Grouped report: `Docs/researches/groups/group-004649-a45fc45296de_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netfilter/nft_fib.sh`
Purpose: exhaustive test of the nft `fib` expression for reverse-path filtering, address type lookup, policy routing, and VRF interactions. Important components are multiple ruleset loaders (`load_ruleset*`), counter/set-based validators (`check_fib_counter`, `check_fib_type_counter`, VRF set checks), and multi-phase topology mutations including VRF + dummy devices. Dependencies: `nft`, namespaces, policy routing, VRF support, dmesg access for logged drops. Risks/study notes: this is one of the more complex orchestration scripts; it relies on exact fib semantics across `prerouting/input/forward/output/postrouting`, so it is valuable for semantic study but fragile across kernel behavior changes.
