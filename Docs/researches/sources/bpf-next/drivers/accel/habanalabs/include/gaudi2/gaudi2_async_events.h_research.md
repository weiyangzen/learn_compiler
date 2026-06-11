# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/gaudi2_async_events.h

Source group: `group-001006-3617432cca70`
Grouped report: `Docs/researches/groups/group-001006-3617432cca70_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/gaudi2_async_events.h`
Purpose: auto-generated enumeration of Gaudi2 asynchronous event IDs.

Important symbols/configuration: `enum gaudi2_async_event_id` maps a very large event space to numeric IDs. Covered classes include PCIe faults/events, ECC single/double-bit errors for many engines, AXI error responses, PLL lock failures, MMU/security faults, BMON/SPMU signals, QM notifications, PSOC GPIO/system alerts, and rotator-specific events such as `GAUDI2_EVENT_ROTATOR0_SERR`, `..._DERR`, `..._AXI_ERROR_RESPONSE`, `..._BMON_SPMU`. `GAUDI2_EVENT_SIZE` terminates the namespace.

Dependencies: semantically depends on the hardware event fabric and on engine counts from `gaudi2.h`, but this file is self-contained as an ABI enum.

Integration role: gives firmware/driver/logging code stable symbolic names for asynchronous interrupt/event payloads. It is likely used in event decode paths, telemetry, and error handling.

Risks: the enum is sparse and huge; hardcoded assumptions about ranges or contiguous groups would be brittle. Because IDs are ABI-like, generator changes would have wide impact on logs, userspace interfaces, or firmware protocols.

Study notes: the file is easier to study by category than by number. The rotator/QM and TPC/MME/NIC sections also reveal how broadly Gaudi2 exposes per-engine fault telemetry.
