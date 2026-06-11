# Research: sources/bpf-next/net/bluetooth/lib.c

Source group: `group-004035-dad1ff0bc148`
Grouped report: `Docs/researches/groups/group-004035-dad1ff0bc148_research.md`

## `sources/bpf-next/net/bluetooth/lib.c`
Purpose: common Bluetooth utility/export file providing address byte-swapping, Bluetooth-status/errno translation, and standardized logging helpers.

Important symbols/configuration: `baswap()` reverses a `bdaddr_t`; `bt_to_errno()` maps Bluetooth/HCI-style status codes to Linux `errno`; `bt_status()` performs the inverse mapping for negative errnos; `bt_info()`, `bt_warn()`, `bt_err()`, plus ratelimited variants centralize logging; `bt_dbg()` and its `bt_dbg_set()` / `bt_dbg_get()` controls exist only under `CONFIG_BT_FEATURE_DEBUG`. `pr_fmt(fmt)` prefixes logs with `"Bluetooth: "`.

Dependencies: Linux export/logging infrastructure (`EXPORT_SYMBOL`, `pr_info`, `pr_warn`, `pr_err`, ratelimited variants, `va_format`), and `net/bluetooth/bluetooth.h` for Bluetooth core types.

Integration role: these helpers are generic library entry points reused across the Bluetooth stack, especially where protocol code needs stable status translation or subsystem-branded logging without duplicating mappings.

Risks: the status mappings are intentionally partial and lossy; unknown Bluetooth codes become `ENOSYS`, and unknown errnos become `0x1f`, so callers must not assume perfect round-tripping. Debug logging is runtime-gated by a static `debug_enable` flag only when the debug config is compiled in.

Study notes: `bt_to_errno()` and `bt_status()` are ABI-relevant because they shape what userspace sees from lower-level Bluetooth failures; if new controller status codes are introduced, this table must be updated explicitly.
