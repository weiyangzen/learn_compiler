# Research: sources/bpf-next/tools/testing/selftests/net/xfrm_policy_add_speed.sh

Source group: `group-004657-68843fe0cda8`
Grouped report: `Docs/researches/groups/group-004657-68843fe0cda8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/xfrm_policy_add_speed.sh`
- Purpose: simple performance benchmark for bulk XFRM policy insertion via `ip -batch`.
- Important symbols/config: `maxpolicies`, `do_dummies4`, `do_bench`; scales policy counts by powers of ten and verifies installed count afterward.
- Dependencies/integration: `lib.sh`, `timeout`, `ip xfrm`, one generated namespace.
- Risks/study notes: failure mode is warning-oriented and benchmark-centric; count verification is coarse and does not inspect policy correctness beyond presence.
