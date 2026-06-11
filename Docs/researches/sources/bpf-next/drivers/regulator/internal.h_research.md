# Research: sources/bpf-next/drivers/regulator/internal.h

Source group: `group-003125-7b0f05bc91fd`
Grouped report: `Docs/researches/groups/group-003125-7b0f05bc91fd_research.md`

## `sources/bpf-next/drivers/regulator/internal.h`
Internal regulator-core header exposing private structures and helpers used within `drivers/regulator/`. Key content is `struct regulator` (consumer-side state, per-suspend-state voltage targets, enable counts, cached links/debugfs), `REGULATOR_STATES_NUM`, logging macros prefixed with regulator names, OF helper declarations, and internal get/bulk-get prototypes. It depends on regulator core public types plus PM suspend enums and integrates as a shared private contract for core/helper code, not for external drivers. Study note: this file explains why other code can compare `reg1->rdev` pointers and why cached error handling in IRQ helpers attaches to `struct regulator_dev` internals not shown here.
