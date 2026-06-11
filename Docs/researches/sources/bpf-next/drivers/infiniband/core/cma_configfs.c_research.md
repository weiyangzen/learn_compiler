# Research: sources/bpf-next/drivers/infiniband/core/cma_configfs.c

Source group: `group-001965-75400ad5fcf5`
Grouped report: `Docs/researches/groups/group-001965-75400ad5fcf5_research.md`

## `sources/bpf-next/drivers/infiniband/core/cma_configfs.c`
Configfs frontend for CMA device-level defaults. It exposes per-device, per-port attributes under a `rdma_cm` subsystem so administrators can inspect/change default RoCE GID mode and default RoCE TOS.

Important symbols and configuration:
- Hierarchy types: `struct cma_dev_group` and `struct cma_dev_port_group`.
- Lookup helpers: `filter_by_name()`, `cma_configfs_params_get()/put()`.
- Exposed attributes: `default_roce_mode` and `default_roce_tos` via `CONFIGFS_ATTR`.
- Subsystem wiring: `make_cma_dev()`, `drop_cma_dev()`, `cma_subsys_group_ops`, `cma_configfs_init()/exit()`.

Dependencies and integration role:
- Depends on CMA internals from `cma_priv.h`: `cma_enum_devices_by_ibdev()`, `cma_get/set_default_gid_type()`, `cma_get/set_default_roce_tos()`, `cma_get_ib_dev()`.
- Uses IB cache helpers from `core_priv.h` for GID type string parsing/rendering.
- Mirrors live CMA devices by name; each device group contains a `ports/` group with numbered port subgroups.

Risks and study notes:
- Runtime lookup is name-based; if device naming changes, configfs lookup semantics depend on `dev_name(&ib_dev->dev)`.
- Lifetime is split between configfs group release hooks and CMA device refcounting; read `make_cma_ports()`, `release_cma_ports_group()`, and `release_cma_dev()` together.
- No policy beyond bounds/parsing; actual validation is delegated to CMA core setters.
