# Research: sources/bpf-next/drivers/soc/fsl/dpio/dpio.c

Source group: `group-003286-74b610b5932a`
Grouped report: `Docs/researches/groups/group-003286-74b610b5932a_research.md`

## `sources/bpf-next/drivers/soc/fsl/dpio/dpio.c`
- Purpose: management-complex command wrapper for DPIO object lifecycle and attributes.
- Important symbols: `dpio_open/close/enable/disable/get_attributes/reset/get_api_version/set_stashing_destination`; all use `struct fsl_mc_command` plus `mc_encode_cmd_header()` and `mc_send_command()`.
- Dependencies/integration: serializes/deserializes layouts from `dpio-cmd.h`; called by the probe/remove logic in `dpio-driver.c`.
- Risks: thin wrappers assume firmware ABI stability; almost no local validation beyond command send result.
- Study notes: `dpio_get_attributes()` copies portal offsets, QBMan version, and clock into the host-side `struct dpio_attr`.
