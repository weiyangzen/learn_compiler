# Research: sources/bpf-next/drivers/ntb/core.c

Source group: `group-002927-e3fc32b167fe`
Grouped report: `Docs/researches/groups/group-002927-e3fc32b167fe_research.md`

## `sources/bpf-next/drivers/ntb/core.c`
Implements the NTB framework bus and device/client registration layer. It is the subsystem glue between NTB hardware devices and NTB client drivers.

Important symbols/configuration:
- Registers a custom bus type `ntb_bus`.
- `__ntb_register_client()` / `ntb_unregister_client()` wrap client driver registration.
- `ntb_register_device()` / `ntb_unregister_device()` wrap NTB device lifecycle and release completion.
- Context plumbing: `ntb_set_ctx()`, `ntb_clear_ctx()`, plus event dispatchers `ntb_link_event()`, `ntb_db_event()`, `ntb_msg_event()`.
- Default topology helpers: `ntb_default_port_number()`, `ntb_default_peer_port_count()`, `ntb_default_peer_port_number()`, `ntb_default_peer_port_idx()`.

Dependencies/integration:
- Depends on `linux/ntb.h` interfaces like `ntb_dev`, `ntb_client`, validation helpers, topology enums, and context ops.
- Hardware drivers call `ntb_register_device()`.
- NTB clients register against the `ntb` bus and receive probe/remove callbacks through this framework.

Risks:
- Event callbacks run under `ctx_lock`; client callbacks must not violate locking assumptions.
- The framework assumes single-context ownership via `ntb_set_ctx()` and rejects rebinds.

Study notes:
- This file is the subsystem ABI anchor: hardware drivers implement `ntb_dev_ops`; client drivers implement `ntb_client_ops`.
