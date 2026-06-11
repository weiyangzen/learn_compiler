# Research: sources/bpf-next/drivers/hv/hv_utils_transport.h

Source group: `group-001875-a2685a2a76a1`
Grouped report: `Docs/researches/groups/group-001875-a2685a2a76a1_research.md`

## `sources/bpf-next/drivers/hv/hv_utils_transport.h`
- Purpose: public interface and state definition for the util transport layer.
- Key symbols/config: `enum hvutil_transport_mode`; `struct hvutil_transport` fields for file ops, misc device, connector IDs, callbacks, message buffer, waitqueue, mutex, and release completion; prototypes for init/send/destroy.
- Dependencies/integration/risk/study notes: this header defines the concurrency model consumed by `hv_kvp.c`, `hv_snapshot.c`, and `hv_utils_transport.c`; the struct layout shows the transport is stateful and single-message-buffered rather than a queued multi-request channel.
