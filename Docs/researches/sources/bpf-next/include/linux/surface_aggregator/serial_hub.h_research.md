# Research: sources/bpf-next/include/linux/surface_aggregator/serial_hub.h

Source group: `group-003817-2272506a7e30`
Grouped report: `Docs/researches/groups/group-003817-2272506a7e30_research.md`

## `sources/bpf-next/include/linux/surface_aggregator/serial_hub.h`
- Purpose: defines the low-level Surface Serial Hub protocol, message layout, request/event ID conventions, and the packet/request transport object model that higher SSAM layers embed.
- Important symbols/config: wire structs `ssh_frame` and `ssh_command`; sizing/offset macros like `SSH_COMMAND_MESSAGE_LENGTH()` and `SSH_MSGOFFSET_*()`; ID helpers for request/event/target validation; transport structs `ssh_packet`, `ssh_request`, and their ops/refcount helpers.
- Dependencies/integration: depends on CRC, kref, ktime, list primitives; higher layers such as `controller.h` use `ssam_span`, `ssh_request`, and message size macros to allocate and submit controller requests.
- Risks/study notes: many invariants are contractual rather than enforced here: raw message buffers are caller-owned and immutable after submission, protocol lengths are physical maxima not operational limits, and target/request ID helpers assume callers obey reserved ranges. This header is central for studying SSAM ABI layout because offsets and packed structs define the on-wire format.
