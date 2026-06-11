# Research: sources/bpf-next/drivers/nfc/st-nci/core.c

Source group: `group-002926-d6b14aa2276f`
Grouped report: `Docs/researches/groups/group-002926-d6b14aa2276f_research.md`

## `sources/bpf-next/drivers/nfc/st-nci/core.c`
Purpose: Core NCI-facing driver for ST chips using the NDLC transport layer.

Important symbols/configuration: proprietary init command via `st_nci_init`, running-state flag `ST_NCI_RUNNING`, transport open/close/send ops, proprietary protocol mapper `st_nci_get_rfprotocol`, and registration path `st_nci_probe/remove`.

Dependencies/integration: depends on `ndlc_*` transport, secure-element helpers (`st_nci_discover_se`, etc.), and vendor command registration. Allocates `nci_dev` with proprietary op table.

Risks/study notes: open/close are mostly transport toggles; `send` returns `-EBUSY` if not marked running. `st_nci_probe` calls `st_nci_vendor_cmds_init` before NCI registration, so failure there aborts device bring-up.
