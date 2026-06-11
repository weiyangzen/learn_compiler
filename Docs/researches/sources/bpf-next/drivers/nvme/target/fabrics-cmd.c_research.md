# Research: sources/bpf-next/drivers/nvme/target/fabrics-cmd.c

Source group: `group-002936-0a7358c354d9`
Grouped report: `Docs/researches/groups/group-002936-0a7358c354d9_research.md`

## `sources/bpf-next/drivers/nvme/target/fabrics-cmd.c`
- Purpose: implements generic NVMe Fabrics capsules outside normal admin/I/O opcodes, especially property access and connect.
- Important symbols/config:
  - Property handlers: `nvmet_execute_prop_set`, `nvmet_execute_prop_get`.
  - Parse/data-length helpers for fabrics admin/I/O: `nvmet_parse_fabrics_admin_cmd`, `nvmet_parse_fabrics_io_cmd`, `nvmet_fabrics_*_cmd_data_len`.
  - Connect flow: `nvmet_parse_connect_cmd`, `nvmet_execute_admin_connect`, `nvmet_execute_io_connect`, `nvmet_install_queue`, `nvmet_connect_result`.
- Dependencies:
  - Controller creation in `core.c`, connect structures, optional auth capsule hooks.
- Integration role:
  - Entry point for unconnected queues and fabrics-specific command routing.
  - Connects host queues to target `nvmet_ctrl`, `nvmet_sq`, and `nvmet_cq` objects.
- Risks:
  - Queue install is sensitive to ordering and ownership transfer via `cmpxchg` on `sq->ctrl` and `cq->ctrl`.
  - Connect validation mixes NVMe status, IPO error attribution, and controller allocation side effects.
  - Admin and I/O connect paths share helpers but differ in controller lookup/creation semantics.
- Study notes:
  - This file is the bridge between transport-delivered fabrics capsules and the core target objects.
  - `nvmet_install_queue` is the concrete queue-binding step to understand after controller allocation.
