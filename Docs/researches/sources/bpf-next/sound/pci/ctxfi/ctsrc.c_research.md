# Research: sources/bpf-next/sound/pci/ctxfi/ctsrc.c

Source group: `group-004243-c7f14ae2ca92`
Grouped report: `Docs/researches/groups/group-004243-c7f14ae2ca92_research.md`

## `sources/bpf-next/sound/pci/ctxfi/ctsrc.c`
- Purpose: resource-manager implementation for sample-rate converters (`SRC`) and SRC input mappers (`SRCIMP`).
- Important symbols/config: `struct src` default config paths for `MEMRD`, `MEMWR`, `ARCRW`; `src_commit_write()` conjugate propagation; `src_mgr_create()/destroy()`; `srcimp_map()/unmap()`, `srcimp_mgr_create()/destroy()`, `srcimp_map_op()`.
- Dependencies/integration: layers on `ctresource.*`, `ctimap.*`, and `struct hw` vtable methods from `cthw20k2.c`. It allocates/programs DSP SRC channels and mapper RAM that feed PCM, mixer, and ring paths.
- Risks/study notes: conjugate programming depends on `conj_mask = hw->src_dirty_conj_mask()`; manager code mixes spinlocks with hardware commits and list manipulation; `MEMRD` allocates multiple contiguous `struct src` objects while other modes allocate one, so lifetime assumptions differ by mode.
