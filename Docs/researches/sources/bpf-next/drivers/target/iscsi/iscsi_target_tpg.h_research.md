# Research: sources/bpf-next/drivers/target/iscsi/iscsi_target_tpg.h

Source group: `group-003355-13f4bb86cae7`
Grouped report: `Docs/researches/groups/group-003355-13f4bb86cae7_research.md`

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_tpg.h`
- Purpose: public header for portal-group lifecycle, network portal management, and per-TPG attribute setters.
- Important symbols/config: prototypes for discovery TPG setup, portal-group enable/disable, `iscsit_tpg_get_node_attrib`, and attribute mutators such as `iscsit_ta_authentication`, `iscsit_ta_default_erl`, `iscsit_ta_login_keys_workaround`.
- Dependencies/integration/risk/study: acts as the outward-facing control plane for TPG code; useful as an index of configurable TPG knobs even though the value validation lives in the `.c` file.
