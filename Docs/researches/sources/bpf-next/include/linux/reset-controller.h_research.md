# Research: sources/bpf-next/include/linux/reset-controller.h

Source group: `group-003807-90b77a2bb0f1`
Grouped report: `Docs/researches/groups/group-003807-90b77a2bb0f1_research.md`

## `sources/bpf-next/include/linux/reset-controller.h`
Purpose: provider-side API for reset controller drivers. Core items are `struct reset_control_ops` and `struct reset_controller_dev`, which carry callback pointers, firmware/DT translation hooks, reset counts, and registration bookkeeping; provider registration is exposed via `reset_controller_register()` and `devm_reset_controller_register()`, with stubs when disabled. Integration role is the bridge between hardware reset-controller drivers and consumer-facing `reset.h` APIs. Risks: translation callbacks (`of_xlate`, `fwnode_xlate`) define the provider’s reset-spec ABI, and incorrect `nr_resets`/cell counts would break all consumers.
