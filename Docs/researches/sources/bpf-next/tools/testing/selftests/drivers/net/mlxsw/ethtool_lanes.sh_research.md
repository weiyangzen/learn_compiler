# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/ethtool_lanes.sh

Source group: `group-004611-b923f1bf527a`
Grouped report: `Docs/researches/groups/group-004611-b923f1bf527a_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/ethtool_lanes.sh`
- Purpose: checks ethtool `lanes` negotiation in both autoneg and forced modes.
- Key symbols/config: `setup_prepare()` first confirms the driver even exposes `Lanes:`. `autoneg()` and `autoneg_force_mode()` iterate supported `(speed, lanes)` pairs derived from `dev_linkmodes_params_get()`, then verify the negotiated lane count via `check_lanes()`.
- Dependencies/integration: depends on `ethtool_lib.sh`, `busywait`, and direct `ethtool -s` operations.
- Risks/study notes: unsupported-lane testing is negative-API coverage. The implementation is compact but slightly rough around variable usage, so this is more of a behavioral than stylistic reference.
