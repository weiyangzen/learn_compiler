# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/mirror_gre_scale.sh

Source group: `group-004611-b923f1bf527a`
Grouped report: `Docs/researches/groups/group-004611-b923f1bf527a_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/mirror_gre_scale.sh`
- Purpose: reusable scale harness for large numbers of IPv6 GRE mirror destinations and matching flower mirror rules.
- Key symbols/config: `mirror_gre_tunnels_create()` builds per-destination addresses, tunnels, and a batch tc file; `mirror_gre_test()` installs capture on each sink tunnel and verifies mirroring.
- Dependencies/integration: sources `mirror_lib.sh` directly and expects the broader mirror test environment to provide `NETIFS`, VRFs, capture helpers, and `check_err_fail`.
- Risks/study notes: this is a library file, not a standalone test runner. It stresses configuration scale and tc batch insertion rather than one specific protocol edge case.
