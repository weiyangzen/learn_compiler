# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mei/sap.h

Source group: `group-002810-c4d2d501f377`
Grouped report: `Docs/researches/groups/group-002810-c4d2d501f377_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mei/sap.h`
Defines the SAP wire protocol and shared ABI between host driver and CSME WLAN firmware: MEI message IDs, SAP message IDs, packed headers, ownership/control messages, NVM payloads, connection state structs, filters, and PLDR payloads. The comments are unusually important here because they describe handshake order, ownership semantics, and how shared memory queues complement low-bandwidth MEI signaling.

This header is the contract consumed by `mei/main.c`, `mei/net.c`, and tracing headers, and it also aliases some MEI auth/cipher enums from `mei/iwl-mei.h`. Risks/study notes: all structs are `__packed` ABI objects, several fields/comments remain `TODO` or deprecated, and version drift is a real concern because queue sizes and notification meanings are versioned elsewhere.
