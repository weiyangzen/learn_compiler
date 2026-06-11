# Research: sources/bpf-next/drivers/gpio/gpiolib-shared.h

Source group: `group-001316-32c25ca494de`
Grouped report: `Docs/researches/groups/group-001316-32c25ca494de_research.md`

## `sources/bpf-next/drivers/gpio/gpiolib-shared.h`
Purpose: declarations and lightweight locking utilities for shared-GPIO support.

Important symbols/configuration:
- Feature-gated APIs: `gpiochip_setup_shared`, `gpio_device_teardown_shared`, `gpio_shared_add_proxy_lookup`.
- `struct gpio_shared_desc`: wraps underlying `gpio_desc`, sleepability, usage/config counters, and either mutex or spinlock.
- `devm_gpiod_shared_get()`.
- `DEFINE_LOCK_GUARD_1(gpio_shared_desc_lock, ...)` plus `gpio_shared_lockdep_assert()`.

Dependencies/integration:
- Consumers of shared GPIOs are expected to use `gpio_shared_desc` locking rather than raw descriptor access.

Risks:
- Header exposes counters/config fields (`cfg`, `usecnt`, `highcnt`) whose update semantics are not visible in this subset; usage discipline likely lives elsewhere.
- Locking is dual-mode (mutex vs spinlock), so callers must use provided guard/assert helpers consistently.

Study notes:
- This header defines the contract: shared descriptors are stateful objects, not plain borrowed `gpio_desc`s.
