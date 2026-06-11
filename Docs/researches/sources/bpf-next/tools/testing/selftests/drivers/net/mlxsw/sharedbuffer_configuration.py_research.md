# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/sharedbuffer_configuration.py

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/sharedbuffer_configuration.py`
- Purpose: Python devlink-SB configurator/verifier that randomizes and restores shared-buffer pool, tc-bind, and port-pool settings while ensuring only the targeted object changes.
- Key symbols/config: `RandomValuePicker`, `RecordValuePicker`, `Pool`/`TcBind`/`PortPool` plus list wrappers; `get_pools`, `get_tcbinds`, `get_portpools`, and `check_*` routines drive JSON `devlink sb ... -j` queries and `devlink sb ... set` commands.
- Dependencies / study notes / risks: uses `subprocess`, `json`, `random`; looks for an `mlxsw_spectrum` device via `devlink -j dev info`. Important constraints are encoded in code: pools `4/8/9/10` cannot change `thtype`, multicast TCs (`tc >= 8`) are skipped, and randomness is fixed with `seed(0)` for reproducibility.
