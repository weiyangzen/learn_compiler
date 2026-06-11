# Research: sources/bpf-next/drivers/nvmem/core.c

Source group: `group-002938-09f6b64b08d6`
Grouped report: `Docs/researches/groups/group-002938-09f6b64b08d6_research.md`

## `sources/bpf-next/drivers/nvmem/core.c`
Purpose: main NVMEM framework implementation for provider registration, sysfs exposure, cell discovery, cell read/write helpers, lookup tables, layout hookup, and provider/device lifetime.

Important symbols: `struct nvmem_cell_entry` is the internal cell record; `nvmem_register()` / `devm_nvmem_register()` create providers; `nvmem_cell_get()` / `nvmem_cell_read()` / `nvmem_cell_write()` are core consumer APIs; `nvmem_access_with_keepouts()` implements masked keepout handling; OF paths import cells from provider DT or fixed layouts; sysfs code creates `/sys/bus/nvmem/devices/.../nvmem` plus optional cell binattrs.

Dependencies/integration: depends on `internals.h`, device model, OF, GPIO write-protect, notifier chains, layout bus helpers, and the NVMEM public headers. It is the subsystem center every provider in this manifest registers into.

Risks/study notes: keepout regions must be sorted/aligned or registration fails. Bitfield cells are handled by in-place shift/mask logic, with separate read and write preparation paths; those are subtle and worth careful study for off-by-one/endianness behavior. `force_ro` sysfs can flip runtime writability only when a provider exposes `.reg_write`.
