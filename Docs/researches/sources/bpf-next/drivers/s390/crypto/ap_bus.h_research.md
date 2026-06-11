# Research: sources/bpf-next/drivers/s390/crypto/ap_bus.h

Source group: `group-003158-2861339aa878`
Grouped report: `Docs/researches/groups/group-003158-2861339aa878_research.md`

## `sources/bpf-next/drivers/s390/crypto/ap_bus.h`
- Purpose: public interface and shared type definitions for the AP bus subsystem.
- Important symbols: AP response codes, device/state-machine enums, `struct ap_driver`, `struct ap_card`, `struct ap_queue`, `struct ap_message`, permission masks, and exported APIs for queueing, flushing, scanning, mask parsing, and ownership checks.
- Dependencies: Linux device model plus s390 AP/ISC headers.
- Integration role: contract between AP bus core and AP drivers/clients; exposes both device model hooks and message-queue APIs.
- Risks: many exported functions assume callers understand locking/state semantics not encoded in the types; several structs mix hardware state, queueing state, and sysfs-visible counters.
- Study notes: read this first when mapping the crypto/AP side; it gives the subsystem vocabulary used by `ap_bus.c`, `ap_queue.c`, and driver modules.
