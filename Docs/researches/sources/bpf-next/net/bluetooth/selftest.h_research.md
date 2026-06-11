# Research: sources/bpf-next/net/bluetooth/selftest.h

Source group: `group-004036-4877eefddf33`
Grouped report: `Docs/researches/groups/group-004036-4877eefddf33_research.md`

## `sources/bpf-next/net/bluetooth/selftest.h`
Purpose: small build-configuration wrapper controlling how Bluetooth self-tests are invoked.

Important symbols/configuration:
- When `CONFIG_BT_SELFTEST` is enabled and Bluetooth is modular, declares `bt_selftest()` for module-init use.
- Otherwise provides an inline no-op `bt_selftest()`.

Dependencies/integration:
- Lets the broader Bluetooth subsystem call `bt_selftest()` uniformly without exposing initcall details.

Risks:
- Behavior is entirely config-dependent; callers must not assume self-tests actually ran unless build settings require it.

Study notes:
- This header exists to hide the built-in vs module initialization split described in `selftest.c`.
