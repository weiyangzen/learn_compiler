# Research: sources/bpf-next/drivers/bus/moxtet.c

Source group: `group-001078-1bae7b28f568`
Grouped report: `Docs/researches/groups/group-001078-1bae7b28f568_research.md`

## `sources/bpf-next/drivers/bus/moxtet.c`
- Purpose: bus driver for the Turris MOX module topology chain over SPI, including module discovery, child-device registration, debugfs access to the shift-register bus, and hierarchical IRQ demultiplexing.
- Important symbols: `mox_module_table[]` maps module IDs to names, IRQ bases, and descriptions. `moxtet_find_topology()` reads the SPI topology stream and populates `modules[]`, `count`, and IRQ routing metadata. `moxtet_add_device()` registers per-slot `moxtet_device`s on the custom `moxtet` bus. `moxtet_irq_setup()` creates an IRQ domain and a threaded parent IRQ handler that re-reads module status and dispatches nested IRQs.
- Dependencies: SPI core for topology and register I/O, OF for child-node/IRQ discovery, Linux custom bus/device core, IRQ domain/nested IRQ APIs, and optional debugfs for raw hex input/output inspection.
- Integration role: acts as both transport and bus enumerator. It turns a serialized hardware module chain into Linux child devices that may bind either through DT matching or a simple module-ID table.
- Risks: topology and IRQ state are inferred from SPI register bytes and module ordering, so mismatched hardware tables or repeated modules can cause IRQ-position errors. `moxtet_register_devices_from_topology()` and OF-based registration can overlap, so duplicate prevention via `bus_for_each_dev` is important. Debugfs `output_write()` directly updates live shift-register output, which is powerful but easy to misuse.
- Study notes: the module index-to-SPI-byte mapping is reversed for writes (`tx[count - idx]`), which is easy to overlook. The IRQ layer is also notable: bits 4+ in each module status nibble are treated as active-low interrupt indicators and translated into nested Linux IRQs.
