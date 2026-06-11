# Research: sources/bpf-next/drivers/s390/crypto/ap_debug.h

Source group: `group-003158-2861339aa878`
Grouped report: `Docs/researches/groups/group-003158-2861339aa878_research.md`

## `sources/bpf-next/drivers/s390/crypto/ap_debug.h`
- Purpose: debug macro header for the AP subsystem.
- Important symbols: severity levels `DBF_ERR`..`DBF_DEBUG`, convenience macros `AP_DBF_ERR/WARN/INFO`, and exported `ap_dbf_info`.
- Dependencies: s390 debug facility.
- Integration role: lightweight logging layer used throughout AP bus and queue code.
- Risks: none beyond standard debug/logging overhead.
- Study notes: the macros explain the many `AP_DBF_*` calls scattered through AP code.
