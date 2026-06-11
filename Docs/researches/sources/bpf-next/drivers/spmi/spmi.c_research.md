# Research: sources/bpf-next/drivers/spmi/spmi.c

Source group: `group-003314-9224f5aa4ccb`
Grouped report: `Docs/researches/groups/group-003314-9224f5aa4ccb_research.md`

## `sources/bpf-next/drivers/spmi/spmi.c`
- Purpose: generic Linux SPMI bus core. It defines controller/device lifecycles, bus matching, command wrappers, runtime PM around client probe/remove, and OF-based child enumeration.
- Important symbols: `spmi_controller_alloc/add/remove`, `spmi_device_alloc/add/remove`, public transfer helpers like `spmi_register_read`, `spmi_ext_register_writel`, and non-data commands like `spmi_command_reset`.
- Configuration/ABI: request validation is enforced here, e.g. 5-bit register reads, extended read/write length caps (`<=16` for 8-bit address, `<=8` for 16-bit address). Tracepoints in `trace/events/spmi.h` are emitted around all transfers.
- Dependencies/integration: controller drivers provide `ctrl->cmd/read_cmd/write_cmd`; OF children are instantiated from `reg = <usid SPMI_USID>` entries; client drivers register via `__spmi_driver_register`.
- Risks: the core trusts controller implementations for actual bus semantics; invalid controller objects are rejected only by type/callback checks. Device naming (`"%d-%02x"`) and matching behavior are stable interface details for driver binding and diagnostics.
- Study notes: read this alongside `include/linux/spmi.h`; this file is thin by design, with almost all hardware-specific behavior delegated to controller drivers such as `spmi-pmic-arb.c`.
