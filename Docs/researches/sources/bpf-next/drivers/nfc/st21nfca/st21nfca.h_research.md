# Research: sources/bpf-next/drivers/nfc/st21nfca/st21nfca.h

Source group: `group-002926-d6b14aa2276f`
Grouped report: `Docs/researches/groups/group-002926-d6b14aa2276f_research.md`

## `sources/bpf-next/drivers/nfc/st21nfca/st21nfca.h`
Purpose: Shared declarations for the ST21NFCA HCI driver family.

Important symbols/configuration: framing size constants for the custom LLC, gate IDs, vendor OUI, SE/DEP/vendor state structs, driver state enum, and all exported helper prototypes.

Dependencies/integration: included across core, transport, DEP, SE, and vendor-command files; defines the in-memory contract for `st21nfca_hci_info`.

Risks/study notes: many asynchronous subsystems share a single `st21nfca_hci_info` object, so the header is useful for understanding ownership of callbacks, timers, and pending SKBs.
