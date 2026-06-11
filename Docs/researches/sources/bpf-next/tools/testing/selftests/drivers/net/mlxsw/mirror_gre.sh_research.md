# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/mirror_gre.sh

Source group: `group-004611-b923f1bf527a`
Grouped report: `Docs/researches/groups/group-004611-b923f1bf527a_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/mirror_gre.sh`
- Purpose: mlxsw-specific GRE mirror offload tests built on the common gretap mirror topology.
- Key symbols/config: adds two failure topologies: `setup_keyful()` for keyed `ip6gretap` and `setup_soft()` for an unsupported soft-device underlay. `test_tos_fixed()` and `test_ttl_inherit()` prove unsupported tunnel attributes veto offload until restored.
- Dependencies/integration: relies on `mirror_lib.sh`, `mirror_gre_lib.sh`, and `mirror_gre_topo_lib.sh`.
- Risks/study notes: the interesting part is offload eligibility, not packet semantics. The actual pass/fail mechanics are abstracted into `quick_test_span_gre_dir()` / `fail_test_span_gre_dir()`.
