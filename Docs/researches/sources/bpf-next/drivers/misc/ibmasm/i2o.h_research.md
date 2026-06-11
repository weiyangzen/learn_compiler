# Research: sources/bpf-next/drivers/misc/ibmasm/i2o.h

Source group: `group-002304-ef2de321089c`
Grouped report: `Docs/researches/groups/group-002304-ef2de321089c_research.md`

## `sources/bpf-next/drivers/misc/ibmasm/i2o.h`
- Purpose: packed header/types and sizing helpers for the lower-level I2O transport envelope used around dot commands.
- Important symbols/configuration: `struct i2o_header`, `I2O_HEADER_TEMPLATE`, `I2O_MESSAGE_SIZE`, `I2O_COMMAND_SIZE`, `outgoing_message_size()`, `incoming_data_size()`.
- Dependencies/integration: `lowlevel.c` wraps/unwraps command buffers with this format before touching mailbox/MFA registers.
- Risks/study notes: `struct i2o_message` stores `void *data` in a packed struct, but transport code treats `&message->data` as payload bytes; this is deliberate for layout but worth tracing carefully.
