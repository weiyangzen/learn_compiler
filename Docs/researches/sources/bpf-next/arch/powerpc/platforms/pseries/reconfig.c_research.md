# Research: sources/bpf-next/arch/powerpc/platforms/pseries/reconfig.c

Source group: `group-000851-ee88c56dfae8`
Grouped report: `Docs/researches/groups/group-000851-ee88c56dfae8_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/reconfig.c`
- Purpose: implements the legacy write-only `/proc/powerpc/ofdt` interface for dynamic OF node/property mutation.
- Key symbols/config: commands are textual (`add_node`, `remove_node`, `add_property`, `remove_property`, `update_property`); helpers parse raw buffers into `struct property` chains and call OF core mutators such as `of_attach_node()`, `of_add_property()`, and `of_update_property()`.
- Dependencies/integration/risk: gated by `security_locked_down(LOCKDOWN_DEVICE_TREE)` and heavily tied to OF internals plus helper code in `of_helpers.h`. Risks are inherent to the interface: ad hoc string parsing, direct device-tree mutation from userspace, limited validation, and special side effects like `slb_set_size()` on certain property names.
