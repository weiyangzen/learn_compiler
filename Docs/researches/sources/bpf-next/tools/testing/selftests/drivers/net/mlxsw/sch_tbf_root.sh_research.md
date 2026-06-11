# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/sch_tbf_root.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/sch_tbf_root.sh`
- Purpose: wrapper for root-TBF selftests in offloaded mlxsw mode.
- Key symbols/config: same pattern: pre-hook with `bail_on_lldpad`, `TCFLAGS=skip_sw`, then source `$lib_dir/sch_tbf_root.sh`.
- Dependencies / study notes / risks: no standalone logic beyond selecting mlxsw execution conditions.
