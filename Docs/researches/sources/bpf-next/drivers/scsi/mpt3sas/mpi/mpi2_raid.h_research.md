# Research: sources/bpf-next/drivers/scsi/mpt3sas/mpi/mpi2_raid.h

Source group: `group-003241-90d907e4c2d4`
Grouped report: `Docs/researches/groups/group-003241-90d907e4c2d4_research.md`

## `sources/bpf-next/drivers/scsi/mpt3sas/mpi/mpi2_raid.h`
- Purpose: integrated RAID management ABI, centered on `MPI2_RAID_ACTION_REQUEST/REPLY` and the action-specific payload unions/structures.
- Important symbols/configuration: `MPI2_RAID_ACTION_*` enumerates control operations such as create/delete volume, disk offline/online/fail, hot spare management, firmware update mode, compatibility check, and start/stop RAID background functions. `MPI2_RAID_ACTION_DATA` overloads the request payload by action; `MPI2_RAID_ACTION_REPLY_DATA` does the same for replies.
- Volume/compatibility structures: `MPI2_RAID_VOLUME_CREATION_STRUCT` describes new arrays, including settings, stripe size, max LBA, name, and a compile-time-sized `PhysDisk[]` array controlled by `MPI2_RAID_VOL_CREATION_NUM_PHYSDISKS`. Compatibility check uses `MPI2_RAID_COMPATIBILITY_INPUT_STRUCT` and `...RESULT_STRUCT`; progress/status reporting uses `MPI2_RAID_VOL_INDICATOR`.
- Dependencies: depends on shared SGE types (`MPI2_SGE_SIMPLE_UNION`) and comments reference RAID config-page defines from `mpi2_cnfg.h` for volume type and write-cache settings.
- Integration role: this is the synchronous control-plane counterpart to the RAID-related async events in `mpi2_ioc.h` (`IR_OPERATION_STATUS`, `IR_VOLUME`, `IR_PHYSICAL_DISK`, `IR_CONFIGURATION_CHANGE_LIST`).
- Risks: `ActionDataWord` semantics change completely by action, so wrong union interpretation is a correctness bug. `MPI2_RAID_VOL_CREATION_NUM_PHYSDISKS` changes struct size at compile time, which is ABI-sensitive if not used consistently. There is an obsolete `MPI2_RAID_VOL_CREATION_USE_DEFAULT_SETTINGS` bit with a warning that it must be shifted to match the real flag.
- Study notes: when reading call sites, first identify `Action`, then map to the correct request union member and expected reply payload shape. The file is more about protocol multiplexing than RAID algorithms.
