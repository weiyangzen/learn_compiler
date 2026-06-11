# Research: sources/bpf-next/include/net/nfc/digital.h

Source group: `group-003838-6a3314740f0e`
Grouped report: `Docs/researches/groups/group-003838-6a3314740f0e_research.md`

## `sources/bpf-next/include/net/nfc/digital.h`
- Purpose: public kernel interface for the NFC Digital protocol stack between the common digital stack and hardware drivers.
- Important symbols: `struct nfc_digital_ops` defines the driver contract for initiator/target mode configuration, async command exchange, listen modes, RF switching, and abort. `struct nfc_digital_dev` stores runtime state including poll sequencing, command work items, protocol state, payload sizing, CRC hooks, and driver-private data.
- Dependencies: built on top of generic NFC core types from `net/nfc/nfc.h` and `sk_buff`; uses workqueues, mutexes, delayed work, and driver-supplied callbacks.
- Integration role: drivers allocate/register an `nfc_digital_dev`, implement `nfc_digital_ops`, and let the common stack orchestrate polling, DEP exchanges, anti-collision, and target-mode behavior.
- Risks/study notes: async callbacks own/free returned `skb`s; timeouts are mandatory for forward progress; RF tech/framing enums are stack-driver ABI and must remain aligned across implementations.
