# Research: sources/bpf-next/drivers/nvme/target/admin-cmd.c

Source group: `group-002935-cd2c4fc43036`
Grouped report: `Docs/researches/groups/group-002935-cd2c4fc43036_research.md`

## `sources/bpf-next/drivers/nvme/target/admin-cmd.c`
- Purpose: NVMe target admin-command parser and executor. It implements queue management, identify, logs, features, async events, keep-alive, and related admin semantics for target controllers.
- Important symbols/configuration:
  - Queue commands: `nvmet_execute_{create,delete}_{sq,cq}` enforce PCI-only behavior and delegate to `ctrl->ops`.
  - Log-page support: `nvmet_execute_get_log_page*` handles supported logs, error log, SMART, changed namespaces, command effects, ANA, endurance groups, features, RMI, reservations.
  - Identify handlers: controller, namespace, active list, descriptor list, command-set-specific variants, endurance-group list, command-set-independent namespace info.
  - Feature handlers: set/get for arbitration, queue count, IRQ coalescing/config, KATO, async event mask, host ID, write protect, reservation notification mask.
  - Dispatch/length helpers: `nvmet_admin_cmd_data_len`, `nvmet_parse_admin_cmd`, `nvmet_get_log_page_len`, `nvmet_feat_data_len`.
- Dependencies:
  - Extensive target-core helpers from `nvmet.h`: request completion/copy helpers, namespace lookup/revalidation, ANA/discovery/passthrough/fabrics routing, keep-alive, reservation helpers.
  - Block stats via `part_stat_read` for SMART/endurance emulation.
  - Optional ZNS handlers via `IS_ENABLED(CONFIG_BLK_DEV_ZONED)`.
- Integration role:
  - Central admin-path dispatcher after request parsing; sets `req->execute` function pointers based on opcode and subsystem/controller type.
  - Populates identify/log data that defines how initiators perceive the target’s capabilities.
  - Delegates transport/controller-specific operations through `ctrl->ops` for PCI-backed queue management and features.
- Risks / tricky areas:
  - Behavior differs sharply between PCI controllers, fabrics controllers, discovery subsystems, and passthrough requests; many paths reject otherwise-standard commands based on controller type.
  - Several log/identify pages are partially emulated or zero-filled; advertised capability bits must stay consistent with what the target actually implements.
  - Namespace and subsystem mutable attributes are protected by locks, but many commands also depend on side effects like `nvmet_ns_changed`/AEN clearing.
  - Error reporting uses `req->error_loc` selectively; correctness matters for standards compliance.
- Study notes:
  - Read `nvmet_parse_admin_cmd` first, then follow the concrete executor functions.
  - The command-effects and identify builders are the best summary of what this target claims to support.
