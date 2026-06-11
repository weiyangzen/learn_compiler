# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/sch_tbf_prio.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/sch_tbf_prio.sh`
- Purpose: same wrapper pattern as above, but for PRIO+TBF selftests.
- Key symbols/config: `sch_tbf_pre_hook`, `TCFLAGS=skip_sw`, source of `$lib_dir/sch_tbf_prio.sh`.
- Dependencies / study notes / risks: thin integration layer only; ensures mlxsw runs the generic suite in offload-only mode and aborts if `lldpad` blocks DCB/qdisc configuration.
