# Research: sources/bpf-next/drivers/gpu/drm/armada/armada_drv.c

Source group: `group-001611-7827dee3f1a2`
Grouped report: `Docs/researches/groups/group-001611-7827dee3f1a2_research.md`

## `sources/bpf-next/drivers/gpu/drm/armada/armada_drv.c`
Top-level Armada DRM master driver: allocates the DRM device, finds linear graphics memory from platform resources, removes firmware framebuffers, initializes mode config and linear `drm_mm`, binds all subcomponents, registers vblank/polling/device nodes, and handles shutdown/unbind. Key symbols are `armada_drm_bind()`, `armada_add_endpoints()`, `armada_drm_probe()`, and the paired LCD/DRM platform drivers. Risks/study notes: it assumes exactly one large memory resource for scanout backing, has two probe paths (`drm_of_component_probe` or platform-data matching), and cleanup correctness depends on ordering across component and mode-config teardown.
