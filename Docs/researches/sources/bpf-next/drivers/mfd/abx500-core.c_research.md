# Research: sources/bpf-next/drivers/mfd/abx500-core.c

Source group: `group-002284-e4510d47e2e8`
Grouped report: `Docs/researches/groups/group-002284-e4510d47e2e8_research.md`

## `sources/bpf-next/drivers/mfd/abx500-core.c`
- Purpose: tiny dispatch layer for ABX500-family children, storing per-parent register-access ops and forwarding helper calls.
- Important symbols: global `abx500_list`; `abx500_register_ops()` stores an `abx500_ops` copy per parent device; `abx500_set/get/mask_and_set_register_interruptible()` and related helpers resolve the parent by `dev->parent` and call the registered hooks.
- Dependencies: linked-list infrastructure and exported symbols consumed by AB8500-family subdrivers.
- Integration role: separates family-independent children from the actual transport/parent implementation, letting children call a common ABI.
- Risks: the global list is not protected by any lock, so registration, removal, and lookups are concurrency-sensitive; removal only unlinks the node and depends on devm lifetime for memory cleanup.
- Study notes: lookup is by exact device pointer identity, not by bus address or type; unsupported operations return `-ENOTSUPP`.
