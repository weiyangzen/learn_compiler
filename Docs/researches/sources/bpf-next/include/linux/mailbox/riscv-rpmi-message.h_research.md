# Research: sources/bpf-next/include/linux/mailbox/riscv-rpmi-message.h

Source group: `group-003772-ef13a84daf67`
Grouped report: `Docs/researches/groups/group-003772-ef13a84daf67_research.md`

## `sources/bpf-next/include/linux/mailbox/riscv-rpmi-message.h`
Declares the RISC-V RPMI wire/message model and Linux mailbox wrapper used to send RPMI requests over `mbox_chan`. Key pieces are version packing macros, packed protocol structs (`rpmi_message_header`, `rpmi_message`, `rpmi_notification_event`), RPMI service-group/service IDs, `enum rpmi_mbox_message_type`, and `struct rpmi_mbox_message` with unions for attribute, request/response, and notification payloads.
Dependencies are explicit: `errno.h`, `mailbox_client.h`, `types.h`, `wordpart.h`; integration point is `rpmi_mbox_send_message()`, which calls `mbox_send_message()` and then forces completion via `mbox_client_txdone()`. Study the error bridge `rpmi_to_linux_error()` and the init helpers first; biggest risks are endianness/packed-layout assumptions, caller-managed buffer lifetimes, and the subtle semantic split between protocol `service_id` and Linux mailbox `type`.
