# Research: sources/bpf-next/drivers/nfc/s3fwrn5/nci.h

Source group: `group-002926-d6b14aa2276f`
Grouped report: `Docs/researches/groups/group-002926-d6b14aa2276f_research.md`

## `sources/bpf-next/drivers/nfc/s3fwrn5/nci.h`
Purpose: Declares Samsung proprietary NCI opcodes, payload/response layouts, and RF configuration API.

Important symbols/configuration: opcodes `NCI_PROP_SET_RFREG`, `START_RFREG`, `STOP_RFREG`, `FW_CFG`; command payloads like `nci_prop_set_rfreg_cmd` and `nci_prop_fw_cfg_cmd`.

Dependencies/integration: included by `core.c` and `nci.c`; exposes the property-op table to the main NCI registration path.

Risks/study notes: payload structs are simple fixed-field wrappers; no explicit packing annotations, so callers rely on natural layout.
