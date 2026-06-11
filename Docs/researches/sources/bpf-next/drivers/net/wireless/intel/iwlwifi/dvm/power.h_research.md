# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/power.h

Source group: `group-002802-4dde6172ced6`
Grouped report: `Docs/researches/groups/group-002802-4dde6172ced6_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/power.h`

Purpose: power-management public header for DVM.

Important symbols/configuration:
- `struct iwl_power_mgr` caches current/next sleep commands, debug override level, and PCI bus PM capability.
- Public APIs: `iwl_power_set_mode()`, `iwl_power_update_mode()`, `iwl_power_initialize()`.

Dependencies:
- Includes `commands.h` for `struct iwl_powertable_cmd`; uses `struct iwl_priv` from including contexts.

Integration role:
- Exposes the minimal power-management state and APIs used by `dev.h`, `main.c`, suspend paths, and other runtime code.

Risks:
- Small interface, but correctness depends on callers respecting mutex/scan/rf-ready assumptions enforced in `power.c`.

Study notes:
- The header is intentionally thin; the substantive policy logic is all in `power.c`.
