# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/ramht.c

Source group: `group-001737-3f28b60cd4b2`
Grouped report: `Docs/researches/groups/group-001737-3f28b60cd4b2_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/ramht.c`
- Purpose: RAM hash table manager mapping `(chid, handle)` pairs to GPU object instances and writing corresponding hardware table entries.
- Important symbols: `nvkm_ramht_hash()` folds handle bits and channel id into a table index; `nvkm_ramht_search()` and `nvkm_ramht_insert()` use linear probing; `nvkm_ramht_update()` binds an object to a GPU object, derives an instance address, updates the CPU shadow array, and writes two 32-bit hardware words; `nvkm_ramht_new()/del()` allocate and destroy the structure and backing GPU object.
- Dependencies/integration: uses `nvkm_gpuobj`, `nvkm_object_bind()`, `nvkm_device->card_type` to choose address encoding, and MMIO-like GPU object map/write helpers. This is part of FIFO/channel object lookup plumbing.
- Risks/study notes: probing never relocates entries on delete; removal just clears the slot, so correctness assumes no tombstone semantics are needed beyond linear scan over full table. The `addr` shift convention (`context |= inst << -addr` vs `>> addr`) is ABI-sensitive and easy to misuse at call sites.
