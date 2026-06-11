# Research: sources/bpf-next/include/target/iscsi/iscsi_target_core.h

Source group: `group-003854-5764cbd91d44`
Grouped report: `Docs/researches/groups/group-003854-5764cbd91d44_research.md`

## `sources/bpf-next/include/target/iscsi/iscsi_target_core.h`
- Purpose: primary iSCSI target-core interface header. It fixes protocol defaults/sanity bounds, declares session/connection/command state machines, and defines the core in-memory objects that bridge iSCSI transport handling to generic target-core via embedded `struct se_cmd`.
- Important symbols/configuration: many protocol defaults such as `ISCSIT_VERSION`, timeout constants, `TA_*` / `NA_*` attribute defaults, and enum tables for connection/session/portal/command states. `session_get_next_ttt()` is the main inline helper, handing out non-`0xFFFFFFFF` transfer tags under `ttt_lock`.
- Key data structures: `iscsit_cmd` is the central per-command object with iSCSI sequencing counters, timers, queue refs, scatter-gather state, embedded `se_cmd`, and recovery metadata. `iscsit_conn` owns socket/thread/timer/login state and command queues. `iscsit_session` tracks CmdSN windowing, connection recovery lists, statistics counters, and target-core session linkage. `iscsi_portal_group`, `iscsi_tiqn`, `iscsi_np`, and ACL/auth structs model configfs-visible fabric objects.
- Dependencies/integration: depends on kernel socket/scheduler/list/timer primitives, SCSI iSCSI protocol types like `itt_t`, and generic target-core definitions from `target_core_base.h`. It includes `iscsi_target_stat.h`, so statistics groups are structurally part of node and target objects. External declarations show integration with transport-specific lookup and CPU-affinity logic.
- Risks/study notes: this is concurrency-heavy API surface with many locks, atomics, completions, timer flags, and cacheline alignment markers. State is split across multiple enums and flags, so recovery/logout/login paths likely depend on exact transitions. Note the typo-like macro `NA_DATAOUT_TIMEOUT_MIX` and comments that encode behavioral policy; these defaults matter when reading configfs code and login negotiation.
