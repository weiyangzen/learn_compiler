# Research: sources/bpf-next/drivers/soc/fsl/dpio/dpio-cmd.h

Source group: `group-003286-74b610b5932a`
Grouped report: `Docs/researches/groups/group-003286-74b610b5932a_research.md`

## `sources/bpf-next/drivers/soc/fsl/dpio/dpio-cmd.h`
- Purpose: on-wire MC command/response layout and command IDs for the DPIO object.
- Important symbols: version constants `DPIO_VER_MAJOR/MINOR`; command encoding macros `DPIO_CMD()` and `DPIO_CMDID_*`; packed command structs `dpio_cmd_open`, `dpio_rsp_get_attr`, and `dpio_stashing_dest`.
- Dependencies/integration: consumed by `dpio.c` to serialize MC commands; relies on little-endian fixed-width fields.
- Risks: ABI-sensitive header; any field/order change would break firmware communication.
- Study notes: `channel_mode` in `dpio_rsp_get_attr` is masked by `DPIO_CHANNEL_MODE_MASK` in the C wrapper.
