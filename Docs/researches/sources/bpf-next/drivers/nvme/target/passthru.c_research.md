# Research: sources/bpf-next/drivers/nvme/target/passthru.c

Source group: `group-002937-f11b9e3bde35`
Grouped report: `Docs/researches/groups/group-002937-f11b9e3bde35_research.md`

## `sources/bpf-next/drivers/nvme/target/passthru.c`
- Purpose: implements NVMe target passthrough mode, where an NVMe-oF target subsystem forwards admin and I/O commands to a backing local NVMe controller with selective emulation/fixups.
- Important symbols/configuration: global `passthru_subsystems` xarray enforces one passthrough subsystem per backing controller instance; `nvmet_passthru_execute_cmd` submits requests through blk-mq; `nvmet_parse_passthru_admin_cmd` and `nvmet_parse_passthru_io_cmd` are the opcode/feature allowlists; `nvmet_passthru_override_id_ctrl/ns/descs` sanitize identify data and capability reporting; `nvmet_passthru_ctrl_enable/disable` bind and unbind a subsystem to a controller path.
- Dependencies: NVMe host stack (`../host/nvme.h`), block layer request execution, the core target request copy helpers from `nvmet.h`, and optional configfs-driven subsystem fields like `passthru_ctrl_path`, `clear_ids`, `admin_timeout`, `io_timeout`.
- Integration role: this is the backend behind `CONFIG_NVME_TARGET_PASSTHRU` hooks declared in `nvmet.h`. It does not register a transport; instead it modifies subsystem/controller behavior so normal target transports can expose a passthrough-backed subsystem.
- Risks: command forwarding is intentionally restricted. Reservations are rejected because backing hardware cannot distinguish remote hosts. Identify data is rewritten, so reported capabilities intentionally diverge from the underlying controller. The SG-to-bio path is single-bio limited and constrains `mdts`; synchronous workqueue execution is required for commands with post-processing or command effects.
- Study notes: the clearest flow is `nvmet_parse_passthru_*` -> `nvmet_setup_passthru_command` -> `nvmet_passthru_execute_cmd`; the identify override helpers show exactly which fields are emulated rather than transparently forwarded.
