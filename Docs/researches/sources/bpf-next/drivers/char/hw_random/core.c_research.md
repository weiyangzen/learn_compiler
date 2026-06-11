# Research: sources/bpf-next/drivers/char/hw_random/core.c

Source group: `group-001083-cffe1378da0e`
Grouped report: `Docs/researches/groups/group-001083-cffe1378da0e_research.md`

## `sources/bpf-next/drivers/char/hw_random/core.c`
- Purpose: Central hwrng framework implementing registration, current-source selection, `/dev/hwrng`, sysfs controls, background entropy feeding, and device-managed wrappers.
- Important symbols: global `current_rng`, `rng_list`, `hwrng_fill` thread, `hwrng_register()`/`hwrng_unregister()`, `set_current_rng()`, `rng_dev_read()`, sysfs attrs `rng_current`, `rng_available`, `rng_selected`, `rng_quality`.
- Dependencies: miscdevice, kthread, RCU, kref, completions, random subsystem (`add_hwgenerator_randomness`).
- Integration role: Arbitrates among multiple provider drivers and exposes both user consumption and entropy injection into the kernel pool.
- Risks: Lifetime is intricate: RCU pointer swaps, kref-driven deferred cleanup, separate read mutex, and background thread; `current_quality` is marked obsolete but still synchronized; read buffering is LIFO-style from the end of `rng_buffer`.
- Study notes: Providers can implement either `.read` or the older `.data_present/.data_read` split; best-quality RNG is auto-selected unless userspace pins one.
