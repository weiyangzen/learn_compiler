# Research: sources/bpf-next/include/linux/mailbox/zynqmp-ipi-message.h

Source group: `group-003772-ef13a84daf67`
Grouped report: `Docs/researches/groups/group-003772-ef13a84daf67_research.md`

## `sources/bpf-next/include/linux/mailbox/zynqmp-ipi-message.h`
Provides the ZynqMP mailbox payload shape for IPI traffic: `struct zynqmp_ipi_message` is a length plus flexible-array payload. The comment states the effective maximum data size is fixed at 32 bytes, but that limit is only documented here, not encoded in the type.
Integration is through generic `mbox_send_message()` callers that pass this struct to a ZynqMP mailbox controller. Risk is obvious: callers must self-enforce the 32-byte limit and ensure the backing allocation matches `len`.
