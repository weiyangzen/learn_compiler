# Research: sources/bpf-next/include/linux/hyperv.h

Source group: `group-003762-005a6a124636`
Grouped report: `Docs/researches/groups/group-003762-005a6a124636_research.md`

## `sources/bpf-next/include/linux/hyperv.h`
Purpose: massive public interface for Hyper-V/VMBus guest support: channel offers/messages, ring buffers, GPADL handling, service GUIDs, driver/device abstractions, request-id management, and packet iteration helpers. Important symbols: `hv_ring_buffer{,_info}`, `vmbus_channel_offer*`, `vmbus_channel`, `hv_driver`, `hv_device`, version constants, ring sizing macros, message/packet structs, send/recv/open/close APIs, GUID macros for built-in services, and helpers like `hv_get_bytes_to_{read,write}()`, `set_channel_pending_send_size()`, `foreach_vmbus_pkt`. Dependencies/integration: ties Linux device model, Hyper-V protocol headers, memory mapping, interrupts, tasklets/workqueues, PCI config-block sideband ops, and VMBus channel lifecycle into one subsystem-facing API. Risks/study notes: many structs are `__packed` wire formats and protocol-stable; ring-buffer concurrency is subtle, with separate ring locks, interrupt masking, and requestor locking; comments around GPADL types, sub-channels, monitored notifications, and confidential channel flags are essential to protocol understanding.
