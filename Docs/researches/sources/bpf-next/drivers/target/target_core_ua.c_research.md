# Research: sources/bpf-next/drivers/target/target_core_ua.c

Source group: `group-003359-18fea4d1870a`
Grouped report: `Docs/researches/groups/group-003359-18fea4d1870a_research.md`

## `sources/bpf-next/drivers/target/target_core_ua.c`
- Purpose: SPC-3 Unit Attention management per initiator/LUN mapping, including allocation, prioritization, dequeue-on-check-condition, and special REQUEST SENSE clearing behavior.
- Important symbols/configuration:
  - Fast-path check: `target_scsi3_ua_check()` suppresses UA reporting for `INQUIRY`, `REPORT_LUNS`, and `REQUEST_SENSE`.
  - Allocation and release: `core_scsi3_ua_allocate()`, `target_ua_allocate_lun()`, `core_scsi3_ua_release_all()`.
  - Consumption paths: `core_scsi3_ua_for_check_condition()` and `core_scsi3_ua_clear_for_request_sense()`.
  - UA interlock behavior depends on `dev->dev_attrib.emulate_ua_intlck_ctrl`.
- Dependencies:
  - Uses `se_ua_cache` from transport initialization, `target_nacl_find_deve()` for mapped-LUN lookup, per-device-entry `ua_list` plus `ua_lock`, and fabric-visible CDB opcode checks.
- Integration role: bridges internal events into standards-visible UNIT ATTENTION delivery. Other subsystems allocate UAs; this file decides when they block command execution and how they are cleared or preserved.
- Risks:
  - Ordering semantics matter: `core_scsi3_ua_allocate()` tries to preserve SPC priority among ASC/ASCQ families, so changes here affect externally observed UA ordering.
  - There is mixed RCU and spinlock use around `deve` and `ua_list`; list lifetime assumptions are important.
  - REQUEST SENSE explicitly clears all pending UAs after returning the first one.
- Study notes:
  - Read `target_scsi3_ua_check()` and `core_scsi3_ua_for_check_condition()` together; they define when UA becomes a CHECK CONDITION versus when it is bypassed.
