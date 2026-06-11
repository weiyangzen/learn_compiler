# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/qos_headroom.sh

Source group: `group-004611-b923f1bf527a`
Grouped report: `Docs/researches/groups/group-004611-b923f1bf527a_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/qos_headroom.sh`
- Purpose: validates mlxsw headroom/buffer accounting across DCB, PFC, MTU, and tc-buffer modes.
- Key symbols/config: JSON readers `get_prio_pg()`, `get_prio_pfc()`, `get_prio_tc()`, `get_buf_size()`, `get_tot_size()` power checks across defaults, ETS, PFC delay, explicit buffer sizes, and “hidden” internal buffers exposed by SPAN.
- Dependencies/integration: uses `lib.sh`, `devlink_lib.sh`, `dcb`, tc root qdiscs, and `bail_on_lldpad`.
- Risks/study notes: assertions are tightly tied to driver accounting semantics and the distinction between visible buffer 0 and invisible/internal reservations. This is one of the richest files for studying mlxsw QoS buffer model behavior.
