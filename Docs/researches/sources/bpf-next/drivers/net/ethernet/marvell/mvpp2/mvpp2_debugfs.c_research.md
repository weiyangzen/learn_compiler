# Research: sources/bpf-next/drivers/net/ethernet/marvell/mvpp2/mvpp2_debugfs.c

Source group: `group-002528-a6e8a8719d90`
Grouped report: `Docs/researches/groups/group-002528-a6e8a8719d90_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/mvpp2/mvpp2_debugfs.c`
- Purpose: debugfs observability for parser entries, classifier C2 entries, classifier flow-table entries, logical flows, and per-port filters/hash-engine state.
- Important symbols: `struct mvpp2_dbgfs_entries` preallocates all debugfs backing objects. Show handlers such as `mvpp2_dbgfs_prs_*`, `mvpp2_dbgfs_flow_*`, and `mvpp2_dbgfs_flow_c2_*` expose live hardware-derived information via seq_file.
- Exposed state: parser entry validity/lookup-id/AI/header bytes/SRAM/hits/port-map; C2 hit counters, default RXQ, RSS enable state; flow lookup/flow-table hit counts; per-port hash HEK options and selected classifier engine; MAC and VID parser filters currently active on each port.
- Dependencies: debugfs/seq_file, classifier helpers from `mvpp2_cls.*`, parser helpers from `mvpp2_prs.*`, and `priv->prs_shadow` state maintained elsewhere.
- Integration role: purely diagnostic, but it mirrors the classifier/parser programming model closely enough to be a useful map of how the rest of the subsystem is expected to behave at runtime.
- Risks: debugfs creation paths ignore many allocation failures except via final cleanup; some files are created with mode `0644` even though only show handlers are defined, so writeability is nominal rather than implemented. State is read live from hardware and shadow tables without extra locking in this file.
- Study notes: this file is valuable for reverse-mapping hardware structures into readable concepts. The directory structure it builds also hints at the driver’s internal decomposition: parser, classifier/C2, flow table, per-port filters, and per-flow per-port RSS/hash state.
