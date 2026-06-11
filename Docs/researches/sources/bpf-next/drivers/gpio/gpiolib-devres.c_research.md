# Research: sources/bpf-next/drivers/gpio/gpiolib-devres.c

Source group: `group-001316-32c25ca494de`
Grouped report: `Docs/researches/groups/group-001316-32c25ca494de_research.md`

## `sources/bpf-next/drivers/gpio/gpiolib-devres.c`
Purpose: resource-managed wrappers around descriptor and gpiochip acquisition/release.

Important symbols/configuration:
- Managed descriptor getters: `devm_gpiod_get*`, `devm_fwnode_gpiod_get_index()`, `devm_gpiod_get_array*`.
- Managed release helpers: `devm_gpiod_put`, `devm_gpiod_put_array`.
- Deprecated escape hatch: `devm_gpiod_unhinge()`.
- Managed chip registration: `devm_gpiochip_add_data_with_key()`.

Dependencies/integration:
- Relies on device devres action API (`devm_add_action_or_reset`, `devm_release_action`, `devm_remove_action_nowarn`).
- Wraps core gpiod/gpiochip functions rather than implementing GPIO logic itself.

Risks:
- Nonexclusive descriptors intentionally suppress duplicate devres actions via `devm_is_action_added()`, so lifetime reasoning differs from exclusive paths.
- `devm_gpiod_unhinge()` is explicitly deprecated and hints at unresolved ownership design issues.

Study notes:
- This file is mostly lifecycle glue; behavior follows underlying `gpiod_*` semantics exactly.
