# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fault/user.c

Source group: `group-001748-8e248fe7208c`
Grouped report: `Docs/researches/groups/group-001748-8e248fe7208c_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fault/user.c`
**Purpose:** Exposes a fault buffer as a user-visible `nvkm_object`. **Key symbols/config:** `nvkm_ufault_map()` maps the buffer through BAR2 using `resource_addr(..., NVKM_BAR2_INST) + buffer->addr`; `nvkm_ufault_uevent()` wires userspace event subscriptions to `buffer->fault->event`; `nvkm_ufault_new()` publishes `entries/get/put` through `nvif_clb069_v0`. **Dependencies/integration:** Uses object/event/memory helpers, the private fault buffer object, and `nvif_unpack()` ABI parsing. **Risks/study notes:** No ownership transfer occurs in dtor; object lifetime is tied to the underlying shared `nvkm_fault_buffer`, so state consistency depends on higher-level fault subdevice lifetime.
