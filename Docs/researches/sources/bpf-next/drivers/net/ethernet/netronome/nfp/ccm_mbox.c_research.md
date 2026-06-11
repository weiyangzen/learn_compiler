# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/ccm_mbox.c

Source group: `group-002603-f7936d0db093`
Grouped report: `Docs/researches/groups/group-002603-f7936d0db093_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/ccm_mbox.c`
- Purpose: implements CCM request/reply transport over the device mailbox using TLV framing, batching queued `skb` messages, and coordinating synchronous callers with asynchronous “posted” operations.
- Important symbols/configuration:
  - `NFP_CCM_MBOX_BATCH_LIMIT`, `NFP_CCM_TIMEOUT`, `NFP_CCM_MAX_QLEN` bound batching, wait time, and queue growth.
  - `enum nfp_net_mbox_cmsg_state` and `struct nfp_ccm_mbox_cmsg_cb` store per-`skb` mailbox lifecycle in `skb->cb`.
  - `nfp_ccm_mbox_max_msg()` derives usable payload from `nn->tlv_caps.mbox_len` minus mailbox/TLV overhead.
  - Entry points: `__nfp_ccm_mbox_communicate()`, `nfp_ccm_mbox_communicate()`, `nfp_ccm_mbox_post()`, alloc/init/cleanup helpers.
- Dependencies:
  - Uses `struct nfp_net` mailbox capability fields and BAR accessors like `nn_writel()`, `nn_readl()`, `nfp_net_mbox_reconfig*()`, `nn_ctrl_bar_lock()`.
  - Depends on CCM header helpers such as `__nfp_ccm_get_tag()`, `nfp_ccm_get_type()`, `__NFP_CCM_REPLY(...)`.
  - Linux queue/work primitives: `sk_buff_head`, waitqueues, workqueues, spinlocks, memory barriers.
- Integration role:
  - Core shared mailbox transport for higher-level CCM users such as TLS crypto requests.
  - Supports synchronous RPC-style requests and posted fire-and-forget requests that may later drive workqueue completion.
- Risks:
  - Correctness relies heavily on `skb->cb` layout, queue ordering, and memory barriers (`smp_wmb/rmb`); subtle races are possible if surrounding assumptions change.
  - `copy_out` matches replies by CCM tag within the queued batch; malformed FW replies can poison multiple queued requests.
  - Posted requests are freed internally; callers must not retain ownership assumptions.
  - Queue backpressure is soft except for non-critical requests; posted floods could still stress resources.
- Study notes:
  - Read `nfp_ccm_mbox_run_queue_unlock()` first: it defines the batch ownership model.
  - `copy_in()` reserves extra TLV space for larger replies; `copy_out()` overwrites the original request buffer in-place for non-posted calls.
  - Timeout handling distinguishes “still queued” vs “already owned by runner”, which is the key unlink/wait nuance.
