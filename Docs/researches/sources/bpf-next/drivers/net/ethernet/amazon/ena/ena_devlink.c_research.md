# Research: sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_devlink.c

Source group: `group-002384-a3ecf44b51a7`
Grouped report: `Docs/researches/groups/group-002384-a3ecf44b51a7_research.md`

## `sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_devlink.c`
- Purpose: ENA devlink integration for driver-init parameters, PHC enable validation, devlink port registration, and reload-based driver reinitialization.
- Important symbols: `ena_devlink_enable_phc_validate()`, `ena_devlink_params_get()`, `ena_devlink_reload_down()`, `ena_devlink_reload_up()`, `ena_devlink_alloc()/free()/register()/unregister()`.
- Dependencies: devlink core, PCI device identity, ENA adapter lifecycle helpers (`ena_destroy_device`, `ena_restore_device`), and PHC support checks.
- Integration role: exposes a generic `ENABLE_PHC` devlink parameter and maps devlink reload to destroy/restore of the ENA device while keeping port registration synchronized.
- Risks: reload assumes `ena_destroy_device()` / `ena_restore_device()` are safe under the surrounding `rtnl_lock`; PHC enable validation is driver-init only, so runtime toggling semantics are intentionally restricted.
- Study notes: the file is mostly control-plane glue. The critical path is how devlink param state feeds `ena_phc_enable()` before device init.
