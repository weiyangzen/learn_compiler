# Research: sources/bpf-next/drivers/target/target_core_internal.h

Source group: `group-003357-65d2172a94d0`
Grouped report: `Docs/researches/groups/group-003357-65d2172a94d0_research.md`

## `sources/bpf-next/drivers/target/target_core_internal.h`
- Purpose: internal cross-file interface for the target core subset shown here.
- Important symbols/configuration: defines `struct target_backend` and `struct target_fabric_configfs`, which hold all backend/fabric configfs `config_item_type` instances. It also centralizes prototypes for device, fabric, HBA, TPG, transport, stats, and xcopy helpers plus configfs root constants like `DB_ROOT_DEFAULT`.
- Dependencies: pulls in configfs/list/types plus public `target_core_base.h`. Many declarations correspond directly to functions implemented in the other files in this work item.
- Integration role: the shared “private header” binding backend registration, fabric configfs setup, runtime command/lun helpers, and support subsystems together without exposing them through the public target headers.
- Risks: this header is the contract surface for many subtle lifetime rules not encoded in types, especially around RCU callbacks (`target_tpg_free_lun`), device iteration, and ACL/LUN mapping. Changes here ripple widely.
- Study notes: useful map for navigating the subsystem. In this subset, the most relevant declarations tie `target_core_device.c`, `target_core_fabric_configfs.c`, `target_core_fabric_lib.c`, `target_core_hba.c`, and the FILEIO/IBLOCK backends together.
