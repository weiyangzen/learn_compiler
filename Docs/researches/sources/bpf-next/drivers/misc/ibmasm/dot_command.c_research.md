# Research: sources/bpf-next/drivers/misc/ibmasm/dot_command.c

Source group: `group-002304-ef2de321089c`
Grouped report: `Docs/researches/groups/group-002304-ef2de321089c_research.md`

## `sources/bpf-next/drivers/misc/ibmasm/dot_command.c`
- Purpose: parser/dispatcher for incoming dot-command messages and constructors for specific outbound dot commands (driver VPD, OS state).
- Important symbols/configuration: `ibmasm_receive_message()` routes by `dot_command_header.type`; `ibmasm_send_driver_vpd()` builds command `4.3.5.10`; `ibmasm_send_os_state()` builds command `4.3.6`.
- Dependencies/integration: sits above `command.c` and below interrupt/I2O transport. The outbound helpers are called during driver init/exit in `module.c`.
- Risks/study notes: message parsing trusts `get_dot_command_size()` enough to cap to `message_size`; VPD command construction uses fixed offsets and string contents, so it is protocol-specific rather than generic.
