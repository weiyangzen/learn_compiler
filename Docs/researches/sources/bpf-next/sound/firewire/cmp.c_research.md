# Research: sources/bpf-next/sound/firewire/cmp.c

Source group: `group-004215-012c50a8b335`
Grouped report: `Docs/researches/groups/group-004215-012c50a8b335_research.md`

## `sources/bpf-next/sound/firewire/cmp.c`
Purpose: generic IEC 61883-1 CMP helper for reserving resources and manipulating iPCR/oPCR state.

Important symbols/configuration: `cmp_connection_*()` API, `pcr_modify()` compare-swap loop, PCR/MPR bitfield helpers, `get_overhead_id()`, and bus-reset handling policy. Dependencies/integration: used by BeBoB stream code; depends on `fw_iso_resources` and `snd_fw_transaction()`. Risks/study notes: correctness relies on compare-swap against FireWire generation, online/in-use checks, and keeping `last_pcr_value` in sync; broken bus-reset handling here would destabilize all CMP users.
