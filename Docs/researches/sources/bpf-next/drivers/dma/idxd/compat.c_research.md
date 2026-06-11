# Research: sources/bpf-next/drivers/dma/idxd/compat.c

Source group: `group-001263-e20ab41cca77`
Grouped report: `Docs/researches/groups/group-001263-e20ab41cca77_research.md`

## `sources/bpf-next/drivers/dma/idxd/compat.c`
Compatibility layer that reintroduces manual `bind`/`unbind` driver attributes for the `dsa` bus through a stub `dsa` driver. `bind_store()` maps target device type to the real driver (`idxd`, `dmaengine`, or `user`), while `unbind_store()` detaches current binding. Integration role is operational rather than functional, providing admin-facing rebinding semantics around the custom bus. Study note: this intentionally bypasses normal automatic matching and is limited by device type and current configuration state.
