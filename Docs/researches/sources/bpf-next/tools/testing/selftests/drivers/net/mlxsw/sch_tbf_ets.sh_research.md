# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/sch_tbf_ets.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/sch_tbf_ets.sh`
- Purpose: mlxsw wrapper for a generic ETS+TBF selftest, forcing hardware-only validation.
- Key symbols/config: defines `sch_tbf_pre_hook()` to call `bail_on_lldpad`, sets `TCFLAGS=skip_sw`, then sources `$lib_dir/sch_tbf_ets.sh`.
- Dependencies / study notes / risks: visible file is only a hook/parameter shim; all actual qdisc and traffic logic is external to the sourced forwarding test.
