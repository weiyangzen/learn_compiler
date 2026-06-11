# Research: sources/bpf-next/drivers/reset/core.c

Source group: `group-003139-9014da6a8851`
Grouped report: `Docs/researches/groups/group-003139-9014da6a8851_research.md`

## `sources/bpf-next/drivers/reset/core.c`
Purpose: Core reset-controller framework: provider registration, consumer acquisition, shared/exclusive semantics, array handling, devres wrappers, firmware-node lookup, and reset-gpio fallback synthesis.

Important symbols/configuration: `struct reset_control` tracks provider link, reference count, ownership mode, deassert/trigger counts, and acquisition lock; `reset_controller_register()/unregister()` manage provider lists; `__fwnode_reset_control_get()` resolves `resets` or `reset-gpios`; bulk/array helpers preserve ordering and rollback semantics; optional `RESET_GPIO` fallback dynamically creates auxiliary reset-gpio devices.

Dependencies/integration: Deeply tied to firmware nodes, OF/ACPI, devres, SRCU, IDA, auxiliary bus, GPIO lookup APIs, and every driver implementing `struct reset_controller_dev`. Default translation is `fwnode_reset_simple_xlate()` when providers do not supply a custom xlate.

Risks/study notes: This file encodes the real subsystem semantics: shared resets are reference-counted on deassert/reset, exclusive resets require acquisition, and provider removal nulls `rcdev` under SRCU rather than forcibly freeing live consumer handles. The reset-gpio path is notable because it synthesizes providers lazily from consumer-side properties, so debugging missing resets may require checking both provider lists and GPIO fallback creation.
