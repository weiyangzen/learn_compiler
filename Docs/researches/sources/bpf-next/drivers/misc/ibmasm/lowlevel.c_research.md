# Research: sources/bpf-next/drivers/misc/ibmasm/lowlevel.c

Source group: `group-002304-ef2de321089c`
Grouped report: `Docs/researches/groups/group-002304-ef2de321089c_research.md`

## `sources/bpf-next/drivers/misc/ibmasm/lowlevel.c`
- Purpose: lowest transport layer for IBM ASM, moving commands through inbound/outbound I2O mailboxes and dispatching IRQ payloads upward.
- Important symbols/configuration: `ibmasm_send_i2o_message()` acquires an inbound MFA, writes `i2o_header` plus dot-command payload via `memcpy_toio()`, and rings the mailbox; `ibmasm_interrupt_handler()` checks SP and mouse interrupts, pulls the outbound MFA, and hands payloads to `ibmasm_receive_message()`.
- Dependencies/integration: depends on mailbox/register helpers in `lowlevel.h`, I2O definitions in `i2o.h`, message dispatcher in `dot_command.c`, and remote input handling in `remote.c`.
- Risks/study notes: command size is capped to `I2O_COMMAND_SIZE`, so oversize commands are truncated rather than rejected beyond buffer checks; IRQ path mixes remote-input and protocol-message handling in one handler.
