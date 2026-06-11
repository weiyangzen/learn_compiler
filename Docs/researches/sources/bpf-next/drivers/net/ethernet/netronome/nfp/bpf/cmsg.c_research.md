# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/bpf/cmsg.c

Source group: `group-002602-fbda7b1666dd`
Grouped report: `Docs/researches/groups/group-002602-fbda7b1666dd_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/bpf/cmsg.c`
- Purpose: control-message transport for offloaded BPF maps and async BPF events over the NFP CCM channel.
- Important symbols/flow:
  - Buffer sizing/allocation helpers: `nfp_bpf_cmsg_alloc()`, `nfp_bpf_cmsg_map_req_size()`, `nfp_bpf_cmsg_map_reply_size()`.
  - Firmware status translation: `nfp_bpf_ctrl_rc_to_errno()` maps `CMSG_RC_*` values to Linux errnos.
  - Map lifecycle/data ops: `nfp_bpf_ctrl_alloc_map()`, `nfp_bpf_ctrl_free_map()`, and `nfp_bpf_ctrl_entry_op()` implement alloc/free/update/delete/lookup/getfirst/getnext.
  - Cache subsystem: `nfp_bpf_ctrl_op_cache_get()/put()` caches GETFIRST/GETNEXT replies and invalidates on update/delete, guarded by `cache_lock`, `cache_gen`, and `cache_blockers`.
- Dependencies: `struct nfp_app_bpf`, `struct nfp_bpf_map`, CCM messaging (`nfp_ccm_communicate()`, `nfp_ccm_rx()`), control-message layouts from `fw.h`, skb helpers, big-endian conversions.
- Integration role: this is the driver’s firmware RPC layer for map operations; `offload.c` map ops call into it, and `main.c` wires `ctrl_msg_rx`/`ctrl_msg_rx_raw` into the app.
- Risks:
  - Cache validity is time-based (`NFP_BPF_MAP_CACHE_TIME_NS`) and generation-based; subtle races are handled, but cache correctness depends on every mutating op being classified correctly.
  - For multi-entry replies, the code accepts partial success (`n_entries > 1 && count`) and suppresses an error; callers must understand that firmware may return “good entries plus one error.”
  - Raw RX only accepts event messages; other raw types are dropped with warning.
- Study notes: key/value packing uses ABI-sized “data[]” arrays with helper accessors rather than explicit structs, so `cmsg_key_sz`/`cmsg_val_sz` are central to correctness.
