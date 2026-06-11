# Research: sources/bpf-next/drivers/misc/vmw_vmci/vmci_handle_array.c

Source group: `group-002312-bc221e0e34ec`
Grouped report: `Docs/researches/groups/group-002312-bc221e0e34ec_research.md`

## `sources/bpf-next/drivers/misc/vmw_vmci/vmci_handle_array.c`
- Purpose: tiny dynamic array utility for `struct vmci_handle`, used by contexts for queue-pair and doorbell tracking.
- Important symbols: `vmci_handle_arr_create`, `vmci_handle_arr_append_entry` with doubling-style growth capped by `max_capacity`, removal by swap-with-tail, and linear membership lookup.
- Dependencies: only depends on slab helpers and VMCI handle definitions.
- Integration role: lightweight building block used throughout context state and notification handoff.
- Risks: `append` may `krealloc` and update the caller’s pointer, so callers must always pass the address of the array pointer when growth is possible; operations are unsynchronized and rely on external locking.
- Study notes: the API is optimized for small unordered sets, not stable ordering.
