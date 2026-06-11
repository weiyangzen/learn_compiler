# Research: sources/bpf-next/drivers/hid/hid-zydacron.c

Source group: `group-001868-b3919bb501b0`
Grouped report: `Docs/researches/groups/group-001868-b3919bb501b0_research.md`

## `sources/bpf-next/drivers/hid/hid-zydacron.c`
- Purpose: Driver for a Zydacron remote control with a broken report descriptor and custom key handling for specific consumer usages.
- Important symbols: `zc_report_fixup()` patches three invalid descriptor bytes in place after matching exact offsets/patterns; `zc_input_mapping()` remaps selected consumer usages to Linux keys and resets `last_key[]`; `zc_raw_event()` synthesizes press/release events for a small set of report IDs/usages and tracks up to four latched keys.
- Dependencies: HID input mapping/raw event hooks plus `hid-ids.h`.
- Integration role: Hybrid quirk driver: descriptor repair for parser success, mapping override for certain usages, and raw-event postprocessing for ephemeral key reports.
- Risks: Descriptor patching is offset-sensitive and mutates the original descriptor buffer directly. Raw handling only recognizes limited report IDs/data values, so unknown remote buttons stay generic or ignored. `last_key[]` assumes at most four concurrent tracked keys.
- Study notes: The combination of `input_mapping` and `raw_event` shows how drivers compensate both descriptor defects and odd runtime key-release behavior.
