# Research: sources/bpf-next/drivers/bus/fsl-mc/fsl-mc-uapi.c

Source group: `group-001077-4c09f40a1199`
Grouped report: `Docs/researches/groups/group-001077-4c09f40a1199_research.md`

## `sources/bpf-next/drivers/bus/fsl-mc/fsl-mc-uapi.c`
- Purpose: userspace passthrough for selected MC commands via a misc device attached to a root DPRC. It validates commands, enforces limited capability checks, and forwards them through an MC portal.
- Important symbols: `struct fsl_mc_cmd_desc`, `fsl_mc_accepted_cmds[]`, `fsl_mc_command_check()`, `fsl_mc_uapi_send_command()`, file ops `fsl_mc_uapi_dev_open/release/ioctl()`, `fsl_mc_uapi_create_device_file()`.
- Dependencies/integration: uses `mc_cmd_hdr_read_cmdid()`, `mc_send_command()`, root-DPRC portal allocation/free (`fsl_mc_portal_allocate/free()`), miscdevice registration, and Linux capability checks (`CAP_NET_ADMIN`).
- Risks/study notes: security model is allowlist-based, not generic. Validation checks command ID mask/value, trailing garbage bytes, token presence, optional module ID range, and capability bits. Study the accepted-command table first; it defines the effective user ABI more than the ioctl number does. Portal sharing is serialized by `local_instance_in_use` plus a mutex.
