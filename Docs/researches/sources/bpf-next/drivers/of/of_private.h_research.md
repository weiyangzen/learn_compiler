# Research: sources/bpf-next/drivers/of/of_private.h

Source group: `group-002940-2955b3dbef62`
Grouped report: `Docs/researches/groups/group-002940-2955b3dbef62_research.md`

## `sources/bpf-next/drivers/of/of_private.h`
- Purpose: private OF internals header collecting defaults, internal APIs, feature-gated stubs, and shared helper macros.
- Important symbols/config: `struct alias_prop`, `OF_ROOT_NODE_{ADDR,SIZE}_CELLS_DEFAULT`, `OF_PHANDLE_ILLEGAL`, `OF_MAX_ADDR_CELLS`, `OF_CHECK_COUNTS()`, `is_pseudo_property()`, internal change/sysfs/overlay/unflatten prototypes.
- Dependencies/integration: central contract across this directory; many functions disappear behind `CONFIG_OF_DYNAMIC`, `CONFIG_OF_KOBJ`, `CONFIG_OF_OVERLAY`, `CONFIG_OF_ADDRESS`, `CONFIG_OF_RESOLVE`, `CONFIG_KUNIT`.
- Risks/study notes: comments distinguish “double-underscore” helpers that bypass reference-taking and therefore require tree locking or detached-tree use; many callers depend on stubbed no-op behavior when configs are off.
