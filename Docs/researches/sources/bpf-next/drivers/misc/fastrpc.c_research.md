# Research: sources/bpf-next/drivers/misc/fastrpc.c

Source group: `group-002303-2c595d534865`
Grouped report: `Docs/researches/groups/group-002303-2c595d534865_research.md`

## `sources/bpf-next/drivers/misc/fastrpc.c`
- Purpose: Qualcomm FastRPC userspace RPC bridge, exposing `/dev/fastrpc-*` misc devices that package buffers/handles into shared-memory payloads and send RPC invocations over `rpmsg` to DSP domains.
- Important symbols: channel/session/user state (`struct fastrpc_channel_ctx`, `fastrpc_session_ctx`, `fastrpc_user`), invocation state `struct fastrpc_invoke_ctx`, dma-buf backed mappings `struct fastrpc_map` / `struct fastrpc_buf`, scalar decoding macros `REMOTE_SCALARS_*`, IOCTL handlers such as `FASTRPC_IOCTL_INVOKE`, `*_MMAP`, `*_MEM_MAP`, `*_GET_DSP_INFO`.
- Dependencies/config: `rpmsg`, `dma-buf`, DMA mapping/SG tables, Qualcomm SCM memory assignment (`qcom_scm_assign_mem`), reserved memory, DT labels for domain selection, and child platform devices for session endpoints (`qcom,fastrpc-compute-cb`).
- Integration role: the rpmsg probe creates one or two misc devices per DSP domain depending on secure/unsigned-PD policy; open allocates a session and per-user tracking; invoke paths marshal arguments into coherent buffers or imported dma-bufs, send `struct fastrpc_msg` to the DSP, and complete pending contexts from the rpmsg callback.
- Risks: lifetime management is complex and split across lists, `kref`s, worker teardown, and rpmsg removal; interrupted user invokes move `mmaps` to `cctx->invoke_interrupted_mmaps`, which are only cleaned on channel removal in visible code; secure/offloaded memory relies on SCM reassignment success for correctness; `ADSP_MMAP_ADD_PAGES_LLC` has a trailing comma in the macro definition, which is harmless while unused here but brittle if referenced in expressions.
- Study notes: the payload format is metadata-first (`remote_arg`, `invoke_buf`, `phy_page`, fd/crc lists) followed by inline copied buffers; secure vs non-secure device nodes are enforced in `is_session_rejected()`, especially for CDSP/GDSP unsigned PD offload.
