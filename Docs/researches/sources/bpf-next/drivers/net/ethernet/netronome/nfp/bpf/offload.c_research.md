# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/bpf/offload.c

Source group: `group-002602-fbda7b1666dd`
Grouped report: `Docs/researches/groups/group-002602-fbda7b1666dd_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/bpf/offload.c`
- Purpose: implements the BPF offload backend: verifier prep/teardown hooks, translation handoff, map allocation/free/update/lookup ops, perf-event delivery, MTU checks, and program DMA loading into hardware.
- Important symbols/flow:
  - Neutral map tracking: `nfp_map_ptr_record()`, `nfp_map_ptrs_record()`, `nfp_map_ptrs_forget()` maintain refcounted map-ID records in `maps_neutral` for perf-event lookup and map-pointer rewrite support.
  - Verifier/offload hooks: `nfp_bpf_verifier_prep()`, `nfp_bpf_translate()`, `nfp_bpf_destroy()`.
  - Map ops: `nfp_bpf_map_alloc/free()`, `nfp_bpf_map_lookup_entry()`, `nfp_bpf_map_update_entry()`, `nfp_bpf_map_get_next_key()`, `nfp_bpf_map_delete_elem()`.
  - Endianness handling: `nfp_map_bpf_byte_swap()` and `_record()` mark/convert atomic-counter words because hardware expects big-endian atomic values.
  - Program load/start/stop: `nfp_net_bpf_load()`, `nfp_net_bpf_start()`, `nfp_net_bpf_stop()`, `nfp_net_bpf_offload()`.
  - Exported ops table: `nfp_bpf_dev_ops`.
- Dependencies: JIT/verifier APIs from `main.h`, control-plane RPCs from `cmsg.c`, hardware config/register helpers from `nfp_net.h`/`nfp_net_ctrl.h`, DMA mapping APIs, Linux BPF offload infrastructure.
- Integration role: this is the runtime backend that turns verified BPF programs/maps into loaded hardware state and exposes map/prog ops to the kernel BPF offload core.
- Risks:
  - Atomic-counter byte order is subtle; the driver enforces zero-initialization constraints to avoid silent corruption.
  - Program load depends on per-vNIC relocation and firmware length/stack limits read from registers.
  - Live reload requires `NFP_NET_BPF_CAP_RELO`; otherwise replacement fails even if initial load works.
- Study notes: this file connects abstract compiler output (`nfp_prog`) to concrete firmware programming and map semantics.
