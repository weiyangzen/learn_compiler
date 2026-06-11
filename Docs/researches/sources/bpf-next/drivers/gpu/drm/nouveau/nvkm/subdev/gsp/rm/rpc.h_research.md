# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/rpc.h

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/rpc.h`
- Purpose: small shared declarations for GSP RPC/message plumbing.
- Important symbols/config: `to_payload_hdr()` helper macro, `r535_gsp_rpc_poll()`, `r535_gsp_msg_recv()`, `r535_gsp_msg_ntfy_add()`, `r535_rpc_status_to_errno()`.
- Dependencies: `rm.h` and `struct nvfw_gsp_rpc` from elsewhere.
- Integration role: bridges RM-layer code to the lower-level GSP queue/message implementation.
- Risks: `to_payload_hdr()` uses `container_of` on `params`, so it assumes exact payload layout conventions.
- Study notes: this header is intentionally narrow; the actual transport mechanics are elsewhere.
