# Research: sources/bpf-next/drivers/mtd/chips/chipreg.c

Source group: `group-002330-dc9b4690bae6`
Grouped report: `Docs/researches/groups/group-002330-dc9b4690bae6_research.md`

## `sources/bpf-next/drivers/mtd/chips/chipreg.c`
- Purpose: global registry for `mtd_chip_driver` instances plus common map-driver probe/destruction helpers.
- Important symbols: `register_mtd_chip_driver()`, `unregister_mtd_chip_driver()`, `do_map_probe()`, and `map_destroy()`.
- Dependencies: a global spinlock-protected linked list of chip drivers, Linux module refcounting (`try_module_get`, `module_put`), and `request_module()` for lazy loading.
- Integration role: every map-style MTD driver registers here; callers use `do_map_probe("name", map)` to find or autoload a probe backend, and later `map_destroy()` to tear the resulting `mtd_info` down.
- Risks and study notes: there is no deduplication or ordering policy in the registry; lifetime rules are split between `drv->destroy`, `map_destroy()`, and the probe driver’s own module refcounting, so ownership of sub-allocations must be checked per backend.
