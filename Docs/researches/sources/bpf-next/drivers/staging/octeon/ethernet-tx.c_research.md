# Research: sources/bpf-next/drivers/staging/octeon/ethernet-tx.c

Source group: `group-003342-c9f9c30c70ee`
Grouped report: `Docs/researches/groups/group-003342-c9f9c30c70ee_research.md`

## `sources/bpf-next/drivers/staging/octeon/ethernet-tx.c`
- Purpose: TX datapath: packet formatting for PKO or POW, queue/backlog accounting via FAU, cleanup tasklet/watchdog, and optional FPA-backed skb reuse.
- Key symbols: `cvm_oct_xmit()`, `cvm_oct_xmit_pow()`, `cvm_oct_free_tx_skbs()`, `cvm_oct_tx_shutdown_dev()`, cleanup tasklet/watchdog, `CVM_OCT_SKB_CB`, `GET_SKBUFF_QOS`.
- Dependencies/integration: tightly coupled to Octeon PKO/POW/FPA/FAU hardware; used by most netdev ops in `ethernet.c`.
- Risks: this is the highest-risk code path in the subset: asynchronous scratch-register use, multi-queue free-list accounting, hardware gather descriptors, reuse-without-free optimization, and special padding/checksum cases all interact. A bug here can leak buffers, double-free, or corrupt packet metadata.
- Study notes: `QUEUE_CORE` vs `QUEUE_HW` distinguishes whether Linux frees the skb later or hardware may recycle the backing buffer directly; POW transmit builds a synthetic `cvmx_wqe` and copies payload into a packet pool buffer.
