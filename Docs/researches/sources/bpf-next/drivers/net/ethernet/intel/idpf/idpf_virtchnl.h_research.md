# Research: sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf_virtchnl.h

Source group: `group-002512-5974e1041793`
Grouped report: `Docs/researches/groups/group-002512-5974e1041793_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf_virtchnl.h`
- Purpose: public interface for the driver’s virtchnl layer, exposing transaction primitives, mailbox/core init, queue/vector/vport control helpers, and selected feature operations.
- Important symbols: `IDPF_VC_XN_DEFAULT_TIMEOUT_MSEC`, `IDPF_VC_XN_IDX_M`, `IDPF_VC_XN_SALT_M`, and `IDPF_VC_XN_RING_LEN` define the transaction cookie layout and ring size. `enum idpf_vc_xn_state` documents the transaction lifecycle, including explicit async and shutdown states.
- Core types: `struct idpf_vc_xn` stores completion, lock, reply buffer metadata, callback, opcode, and cookie identity; `struct idpf_vc_xn_params` is the call-site contract for send/recv buffers, timeout, async mode, and opcode. `async_vc_cb` is the callback ABI for async completions.
- Queue-set abstraction: `struct idpf_queue_ptr` is a tagged union over RX/TX/buffer/completion queue pointers, and `struct idpf_queue_set` is a flexible-array aggregate used by chunked queue operations. This is the main cross-file batching abstraction for selective queue config/enable/disable/map flows.
- Integration role: this header ties the driver core, PTP support, XDP/queue code, and mailbox transport together. Most functions declared here are implemented in `idpf_virtchnl.c`, while consumers elsewhere use the declarations without needing control-plane internals.
- Risks/study notes: the exposed API mixes low-level transport (`idpf_send_mb_msg`) with high-level policy operations (`idpf_send_create_vport_msg`, RSS, MAC filters, SR-IOV), so call sites need to understand which helpers are synchronous, async, or lifetime-sensitive. The async callback warning in `struct idpf_vc_xn_params` is important: stack-backed receive buffers are unsafe for async transactions.
