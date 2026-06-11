# Research: sources/bpf-next/drivers/target/target_core_ua.h

Source group: `group-003359-18fea4d1870a`
Grouped report: `Docs/researches/groups/group-003359-18fea4d1870a_research.md`

## `sources/bpf-next/drivers/target/target_core_ua.h`
- Purpose: small UA interface header exporting ASC/ASCQ constants, the `se_ua_cache` declaration, and function prototypes used by the rest of target core.
- Important symbols/configuration:
  - Defines ASCQ constants for 0x29, 0x2A, 0x2C, and 0x3F families, e.g. `ASCQ_29H_BUS_DEVICE_RESET_FUNCTION_OCCURRED`, `ASCQ_2AH_ASYMMETRIC_ACCESS_STATE_CHANGED`, `ASCQ_3FH_REPORTED_LUNS_DATA_HAS_CHANGED`.
  - Declares the main UA entry points: `target_scsi3_ua_check()`, `core_scsi3_ua_allocate()`, `target_ua_allocate_lun()`, `core_scsi3_ua_for_check_condition()`, `core_scsi3_ua_clear_for_request_sense()`.
- Dependencies: includes `target_core_base.h`; consumers also rely on `se_ua_cache` being initialized by transport code.
- Integration role: shared contract between UA implementation and callers in transport/ALUA/PR/TPG/SPC paths that need to create or consume UNIT ATTENTION conditions.
- Risks/study notes:
  - Several macro names preserve legacy misspelling (`OCCURED`), so search by semantic meaning as well as exact spelling.
  - This header is the quick reference for which UA reasons are explicitly named in this subset.
