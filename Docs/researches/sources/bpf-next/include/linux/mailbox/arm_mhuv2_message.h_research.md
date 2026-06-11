# Research: sources/bpf-next/include/linux/mailbox/arm_mhuv2_message.h

Source group: `group-003771-6649783570b4`
Grouped report: `Docs/researches/groups/group-003771-6649783570b4_research.md`

## `sources/bpf-next/include/linux/mailbox/arm_mhuv2_message.h`
- Purpose: message payload descriptor for ARM MHUv2 mailbox data-transfer protocol.
- Important symbols: `struct arm_mhuv2_mbox_msg { void *data; size_t len; }`.
- Dependencies/integration: mailbox clients/controllers share this struct when sending variable-length payloads.
- Risks/study notes: ownership/lifetime of `data` is not specified here and must be defined by the mailbox driver/client contract.
