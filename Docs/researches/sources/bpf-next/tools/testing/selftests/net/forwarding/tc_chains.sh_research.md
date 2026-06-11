# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/tc_chains.sh

Source group: `group-004644-6a76c242f0f2`
Grouped report: `Docs/researches/groups/group-004644-6a76c242f0f2_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/tc_chains.sh`
Purpose: tests tc chain creation, reachability via `goto chain`, and chain templates.

Important symbols/configuration: `unreachable_chain_test()` confirms a filter in chain 1 is inert until linked; `gact_goto_chain_test()` makes the default-chain rule jump to chain 1. `create_destroy_chain()` and `template_filter_fits()` exercise JSON chain introspection and per-chain flower templates.

Dependencies: `tc_common.sh`, `lib.sh`, `jq`, and harness helper `check_tc_chain_support`.

Integration role: covers chain control-plane semantics as well as enforcement of chain-local filter templates.

Risks/study notes: template tests intentionally expect some insertions to fail; this is a good file for understanding tc’s “chain as schema boundary” behavior.
