# Research: sources/bpf-next/drivers/gpio/gpiolib-legacy.c

Source group: `group-001316-32c25ca494de`
Grouped report: `Docs/researches/groups/group-001316-32c25ca494de_research.md`

## `sources/bpf-next/drivers/gpio/gpiolib-legacy.c`
Purpose: compatibility layer for deprecated integer GPIO APIs.

Important symbols/configuration:
- `gpio_request()`, `gpio_free()`, `gpio_request_one()`.
- Managed legacy wrapper: `devm_gpio_request_one()`.

Dependencies/integration:
- Converts legacy integer GPIO numbers to descriptors with `gpio_to_desc()`.
- Uses descriptor request/direction APIs under the hood.

Risks:
- `gpio_request()` returns `-EPROBE_DEFER` when `gpio_to_desc()` is absent, preserving historical “may appear later” semantics.
- These APIs are deprecated; they preserve old behavior rather than enforcing newer descriptor conventions.

Study notes:
- Small file, mainly valuable for understanding legacy consumers and probe-deferral compatibility.
