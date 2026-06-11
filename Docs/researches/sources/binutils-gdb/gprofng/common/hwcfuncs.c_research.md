# Research: sources/binutils-gdb/gprofng/common/hwcfuncs.c

Source group: `group-000456-1aa00e272930`
Grouped report: `Docs/researches/groups/group-000456-1aa00e272930_research.md`

## `sources/binutils-gdb/gprofng/common/hwcfuncs.c`
- Purpose: generic hardware-counter support layer that parses user/descriptor input, buffers init-time error messages, owns active `Hwcentry` state, and dispatches to the selected driver.
- Important symbols/config:
  - Global active-counter state: `hwcdef_cnt`, `hwcdef[MAX_PICS]`, `hwctable[MAX_PICS]`, `cpcN_npics`.
  - Default stub driver functions return failure/no-op; `hwcdrv_default` is used if real driver init fails.
  - Error buffering: `hwcfuncs_errmsg_get()`, `hwcfuncs_int_capture_errmsg()`, `hwcfuncs_int_logerr()`.
  - Parsing helpers: `process_data_descriptor()`, `process_hwcentrylist()`, `hwcfuncs_parse_attrs()`, `hwcfuncs_parse_ctr()`.
  - Driver bootstrap: `get_hwcdrv()` selects `hwcdrv_pcl_api`, calls `hwcdrv_init`, and falls back to default.
- Dependencies: depends on `hwcdrv.h` and `hwcfuncs.h`; externally references `hwcdrv_pcl_api` from `hwcdrv.c`.
- Integration role:
  - Accepts collector-built descriptor strings or direct `Hwcentry` arrays.
  - Normalizes active counter definitions, then calls `hwcdrv_driver->hwcdrv_create_counters()`.
  - Exposes currently bound counters via `hwcfuncs_get_ctrs()`.
- Risks:
  - `clear_hwcdefs()` comment explicitly notes string/reg-list leaks.
  - `process_hwcentrylist()` sets missing `name`/`int_name` to string literals `"NULL"`, which changes ownership expectations.
  - Parsing is delimiter-based and mutates temporary copies; malformed descriptor strings fail late and may leave partial state.
  - Error-message buffering is documented as not MT-safe.
- Study notes:
  - The descriptor format parsed by `process_data_descriptor()` is richer than the legacy doc comment and now includes perf-event type/config/config1 and optional `m<min_time>`.
  - `get_hwcdrv()` is the boundary between generic code and Linux perf implementation.
