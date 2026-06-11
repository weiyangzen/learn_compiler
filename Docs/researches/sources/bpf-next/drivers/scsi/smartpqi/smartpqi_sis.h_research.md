# Research: sources/bpf-next/drivers/scsi/smartpqi/smartpqi_sis.h

Source group: `group-003279-e447ae7003c9`
Grouped report: `Docs/researches/groups/group-003279-e447ae7003c9_research.md`

## `sources/bpf-next/drivers/scsi/smartpqi/smartpqi_sis.h`
- Purpose: public SIS interface header for the SmartPQI driver subset, exposing controller-management entry points and the tunable `sis_ctrl_ready_timeout_secs`.
- Important symbols/deps: readiness helpers, capability fetchers, interrupt/shutdown/reset helpers, kdump/logging APIs, and `sis_verify_structures()`; all functions operate on `struct pqi_ctrl_info`.
- Risks/study notes: this file is thin but important as the contract boundary between core driver code and the SIS MMIO/protocol implementation.
