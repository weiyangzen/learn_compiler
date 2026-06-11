# Research: sources/bpf-next/drivers/bus/fsl-mc/obj-api.c

Source group: `group-001077-4c09f40a1199`
Grouped report: `Docs/researches/groups/group-001077-4c09f40a1199_research.md`

## `sources/bpf-next/drivers/bus/fsl-mc/obj-api.c`
- Purpose: generic open/close/reset wrappers for MC objects keyed by object-type strings.
- Important symbols: `fsl_mc_get_open_cmd_id()`, `fsl_mc_obj_open()`, `fsl_mc_obj_close()`, `fsl_mc_obj_reset()`.
- Dependencies/integration: uses command IDs from `fsl-mc-private.h`, `mc_encode_cmd_header()`, and `mc_send_command()`. This is a convenience layer above the raw command transport.
- Risks/study notes: supported object types are hardcoded in `fsl_mc_get_open_cmd_id()`. Unknown strings return `-ENODEV`; adding a new MC object type requires updating both this table and the device-type mapping in `fsl-mc-bus.c`.
