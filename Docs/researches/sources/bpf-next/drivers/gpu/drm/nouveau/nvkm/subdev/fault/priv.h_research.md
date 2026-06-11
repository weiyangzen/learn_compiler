# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fault/priv.h

Source group: `group-001748-8e248fe7208c`
Grouped report: `Docs/researches/groups/group-001748-8e248fe7208c_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fault/priv.h`
**Purpose:** Private fault-subdevice interface and per-buffer state shared by implementation files. **Key symbols/config:** `struct nvkm_fault_buffer` embeds `nvkm_object`, buffer MMIO state (`entries`, `get`, `put`), backing memory, GPU address, and interrupt handle; `struct nvkm_fault_func` is the generation hook table for subdev lifecycle, buffer ops, and user exposure. **Dependencies/integration:** Pulls in fault core API plus event/object infrastructure; exposes GP100/GV100/TU102-adjacent helpers and `nvkm_ufault_new()` for user objects. **Risks/study notes:** Buffer behavior is heavily callback-driven, so tracing the active `nvkm_fault_func` instance is the main way to understand runtime behavior.
