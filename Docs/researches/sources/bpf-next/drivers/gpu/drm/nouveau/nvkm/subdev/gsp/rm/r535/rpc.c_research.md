# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/rpc.c

Source group: `group-001750-d5c64ef9a54f`
Grouped report: `Docs/researches/groups/group-001750-d5c64ef9a54f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/rpc.c`
- Purpose: implements r535 GSP RPC/message-queue transport, including message framing, continuation splitting/reassembly, notification dispatch, and reply handling.
- Important symbols: `r535_gsp_msgq_wait`, `r535_gsp_msgq_recv`, `r535_gsp_cmdq_push`, `r535_gsp_msg_recv`, `r535_gsp_rpc_get`, `r535_gsp_rpc_push`, `r535_rpc_status_to_errno`, exported table `r535_rpc`.
- Dependencies: `rm/rpc.h`, `nvrm/rpcfn.h`, shared queue state initialized by `gsp.c`, Falcon kick register `0xc00`.
- Integration role: this is the transport beneath all higher-level alloc/control/RPC helpers. `gsp.c` boot/init logic depends on it for every command and notification.
- Risks: transport code is subtle. Queue wrap handling, size accounting, and split-message continuation logic are all failure-prone; RPC status mapping is intentionally lossy and currently collapses most unknown errors to `-EINVAL`.
- Study notes: the code distinguishes GSP message element headers from embedded RPC headers; large RPC payloads are chunked into `CONTINUATION_RECORD` messages and reassembled on receive.
