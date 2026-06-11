# Research: sources/bpf-next/drivers/block/drbd/drbd_polymorph_printk.h

Source group: `group-001062-26d53c4e73bf`
Grouped report: `Docs/researches/groups/group-001062-26d53c4e73bf_research.md`

## `sources/bpf-next/drivers/block/drbd/drbd_polymorph_printk.h`
- Purpose: typed logging wrappers for DRBD objects. The macros select the correct prefix format for `drbd_device`, `drbd_peer_device`, `drbd_resource`, or `drbd_connection` at compile time.
- Important symbols/configuration:
  - `drbd_printk(...)` uses nested `__builtin_choose_expr` plus `__builtin_types_compatible_p` to dispatch by pointer type.
  - `dynamic_drbd_dbg(...)` mirrors that behavior for dynamic debug.
  - `DEFINE_DYNAMIC_DEBUG_METADATA` / `__dynamic_pr_debug` / `DYNAMIC_DEBUG_BRANCH` are stubbed when `CONFIG_DYNAMIC_DEBUG` is absent, preserving call sites without feature support.
  - Severity shorthands (`drbd_err`, `drbd_warn`, `drbd_info`, etc.) layer on top of `drbd_printk`.
  - `D_ASSERT` and `expect` provide assertion-style diagnostics; `expect` returns a boolean and is rate-limited with `drbd_ratelimit()`.
- Dependencies/integration:
  - Assumes DRBD core structs expose `resource`, `name`, `vnr`, and `minor`.
  - Wraps kernel `printk`, dynamic debug infrastructure, and ratelimit helpers.
  - Used as the common logging surface across the DRBD subsystem; `drbd_nl.c` relies on these macros heavily.
- Risks:
  - This is macro-heavy and type-sensitive; incorrect object types fail via dedicated `*_wrong_object_type()` symbols, so compile-time behavior matters.
  - Because dispatch is done in macros, argument side effects and type decay need care at call sites.
  - Prefix formatting is part of operator-facing diagnostics; changing it affects log parsing and support workflows.
- Study notes:
  - This header is small but high leverage: understanding its type-dispatch pattern helps decode logging throughout the driver.
