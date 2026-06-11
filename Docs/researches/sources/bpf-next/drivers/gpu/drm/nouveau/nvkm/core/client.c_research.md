# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/client.c

Source group: `group-001736-a8e7c0a23b26`
Grouped report: `Docs/researches/groups/group-001736-a8e7c0a23b26_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/client.c`
Purpose: implements backend-side client object creation and child class exposure. Important symbols: `nvkm_client_new`, `nvkm_uclient_new`, `nvkm_client_child_get`, static `nvkm_client` object funcs. Dependencies/integration: root of the NVKM object tree servicing NVIF `NEW` requests for client/device children. Risks/study notes: object ownership is layered manually by copying handle/object/client fields after `nvkm_client_new`.
