# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/client.c

Source group: `group-001749-eb34180b9fc6`
Grouped report: `Docs/researches/groups/group-001749-eb34180b9fc6_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/client.c`
- Purpose: generic client-side lifecycle for RM-backed users of GSP.
- Important symbols: `nvkm_gsp_client_ctor()` allocates an IDR slot, initializes the object/event list, and calls `gsp->rm->api->client->ctor`; `nvkm_gsp_client_dtor()` frees the RM client object and removes the IDR entry.
- Dependencies/integration: depends on RM API presence and handle macros like `NVKM_RM_CLIENT(id)`.
- Risks/study notes: cleanup correctness relies on `client->object.client` state; IDR allocation range is tied to the handle encoding scheme.
