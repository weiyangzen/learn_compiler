# Research: sources/bpf-next/drivers/misc/ibmasm/command.c

Source group: `group-002304-ef2de321089c`
Grouped report: `Docs/researches/groups/group-002304-ef2de321089c_research.md`

## `sources/bpf-next/drivers/misc/ibmasm/command.c`
- Purpose: serialized command queue for IBM ASM dot commands sent to the service processor.
- Important symbols/configuration: `ibmasm_new_command()` allocates refcounted command objects and buffers; `ibmasm_exec_command()` sends immediately if idle or queues otherwise; `ibmasm_receive_command_response()` copies MMIO response into the current command, marks completion, wakes waiters, and advances the queue.
- Dependencies/integration: depends on `struct service_processor`, `ibmasm_send_i2o_message()` from `lowlevel.c`, and refcount helpers/macros in `ibmasm.h`. It is the transport-independent sequencing layer used by dot-command, heartbeat, and reverse-heartbeat code.
- Risks/study notes: freeing removes `queue_node`, so list state must be initialized correctly; completion state is shared between IRQ context and sleepers, guarded partly by `sp->lock` and waitqueues.
