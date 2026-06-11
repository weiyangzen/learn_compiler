# Research: sources/bpf-next/drivers/gpu/drm/ci/dt-binding-check.sh

Source group: `group-001622-5929a8dbc842`
Grouped report: `Docs/researches/groups/group-001622-5929a8dbc842_research.md`

## `sources/bpf-next/drivers/gpu/drm/ci/dt-binding-check.sh`
- Purpose: shell wrapper for `make dt_binding_check` under a pre-created Python venv.
- Important symbols/config: activates `VENV_PATH`, runs `make -j... dt_binding_check DT_SCHEMA_FILES=...`, captures stderr in `dt-binding-check.log`, exits `102` if log is non-empty despite build success.
- Dependencies/integration/risk/study notes: depends on venv/bootstrap from CI YAML and kernel build system target support; integration role is bindings-focused validation; risk is that all stderr is treated as warnings/errors log, so tool noise changes job result semantics.
