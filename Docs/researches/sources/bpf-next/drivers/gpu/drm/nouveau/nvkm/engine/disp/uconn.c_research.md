# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/uconn.c

Source group: `group-001739-c9f78fd59f64`
Grouped report: `Docs/researches/groups/group-001739-c9f78fd59f64_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/uconn.c`
Userspace-facing connector object implementation: constructor maps internal connector types to NVIF connector types, destructor clears ownership, and uevent wiring maps plug/unplug/IRQ subscriptions onto GSP RM events, AUX events, or GPIO HPD events depending on platform/output shape. Important helpers are the three event translators and `nvkm_uconn_uevent()`, which finds a representative `nvkm_outp` for a connector and chooses the backing event source. Dependencies include `core/event`, GPIO, I2C, and connector/output internals. Risks are mismatches between connector type and event source, especially the explicit DP IRQ hack exceptions and the assumption that one matching outp is enough to represent a connector.
