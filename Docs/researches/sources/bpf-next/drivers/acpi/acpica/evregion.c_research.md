# Research: sources/bpf-next/drivers/acpi/acpica/evregion.c

Source group: `group-001022-210ba777c43e`
Grouped report: `Docs/researches/groups/group-001022-210ba777c43e_research.md`

## `sources/bpf-next/drivers/acpi/acpica/evregion.c`
- Purpose: operation-region runtime dispatch, region attach/detach, `_REG` execution, and address-space-wide `_REG` walks.
- Important symbols: `acpi_ev_initialize_op_regions`, `acpi_ev_address_space_dispatch`, `acpi_ev_detach_region`, `acpi_ev_attach_region`, `acpi_ev_execute_reg_method`, `acpi_ev_execute_reg_methods`, static `acpi_ev_reg_run`, static `acpi_ev_execute_orphan_reg_method`.
- Dependencies: handler objects from `evhandler.c`, interpreter enter/exit helpers, namespace walking/search, `_REG` method evaluation, and region secondary objects for cached context/method state.
- Integration role: this is the runtime gateway from field/region accesses to installed address-space handlers and the subsystem that keeps AML `_REG` contracts in sync with handler connection state.
- Risks: region setup and handler calls may execute outside the interpreter lock. Shared handler context for GSBUS/GPIO is mutex-protected because per-access connection parameters are injected into the shared context. `_REG` invocation state is tracked with `AOPOBJ_REG_CONNECTED`, and mismatch suppression can hide duplicate connect/disconnect calls.
- Study notes: `acpi_ev_address_space_dispatch` has several address-space-specific branches; PCC, FFH, GPIO, and GSBUS each get extra setup beyond a generic handler call.
