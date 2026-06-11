# Research: sources/bpf-next/net/nfc/hci/llc.c

Source group: `group-004119-c226849b3474`
Grouped report: `Docs/researches/groups/group-004119-c226849b3474_research.md`

## `sources/bpf-next/net/nfc/hci/llc.c`
- Purpose: registry and factory for HCI LLC engines.
- Important symbols: global `llc_engines` list; `nfc_llc_init/exit`; `nfc_llc_register`; engine lookup `nfc_llc_name_to_engine`; instance lifecycle `nfc_llc_allocate/free`; thin wrappers `start/stop/rcv_from_drv/xmit_from_hci`.
- Dependencies: engine implementations register via `nfc_llc_nop_register()` and optionally `nfc_llc_shdlc_register()`.
- Integration role: decouples HCI core from concrete link-layer control implementations by name-based registration and per-device instantiation.
- Risks: registry is a plain global list with no locking in this file; safe use assumes init-time registration and controlled teardown.
- Study notes: the LLC abstraction is minimal: per-engine `init/deinit/start/stop/rcv/xmit` plus RX/TX headroom reporting.
