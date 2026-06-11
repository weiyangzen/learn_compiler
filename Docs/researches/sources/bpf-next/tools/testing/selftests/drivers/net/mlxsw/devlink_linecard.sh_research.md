# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/devlink_linecard.sh

Source group: `group-004611-b923f1bf527a`
Grouped report: `Docs/researches/groups/group-004611-b923f1bf527a_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/devlink_linecard.sh`
- Purpose: covers devlink line card lifecycle: unprovision, provision as `16x100G`, and activate.
- Key symbols/config: state polling is built around `lc_state_get()`, `lc_wait_until_state_changes()`, `lc_wait_until_state_becomes()`, and `lc_port_count_get()`. `supported_types_check()`, `ports_check()`, and nested `devlink dev info` checks validate both provisioning metadata and resulting port instantiation.
- Dependencies/integration: depends on `lib.sh` and `devlink_lib.sh`, heavy `jq` parsing, and `DEVLINK_DEV`. `LC_SLOT` is mandatory in `setup_prepare()`.
- Risks/study notes: this script is timeout-driven (`PROV_UNPROV_TIMEOUT`, `ACTIVATION_TIMEOUT`) and assumes state strings returned by `devlink lc show` stay stable. It is also unusual in that `NUM_NETIFS` is set late because ports do not exist at script start.
