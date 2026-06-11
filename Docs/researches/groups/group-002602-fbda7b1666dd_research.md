## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/abm/main.h`
- Purpose: shared ABI/state header for the NFP ABM traffic-control offload path. It defines the driver-side model for RED/GRED/MQ qdiscs, per-link queue state, stats containers, and the control-plane entry points used by the rest of the ABM code.
- Important symbols/config:
  - `NFP_ABM_STATS_REFRESH_IVAL` throttles hardware stats refreshes to 2.5 ms.
  - `enum nfp_abm_q_action` is the firmware action set for threshold crossings.
  - `struct nfp_abm` holds firmware capability/state: band counts, supported actions, threshold/action arrays, priority-map sizing, runtime symbols (`q_lvls`, `qm_stats`, `q_stats`), and `eswitch_mode`.
  - `struct nfp_qdisc` is the core in-memory qdisc tree node, with `use_cnt`, `children`, `params_ok`, `offload_mark`, `offloaded`, plus MQ or RED/GRED-specific stats/config.
  - `struct nfp_abm_link` ties one vNIC to queue topology, DSCP/default-band state, the root qdisc, and a radix tree of tracked qdiscs.
- Dependencies: Linux TC/devlink APIs, radix tree/list helpers, `MAX_DPs`, `nfp_app`, `nfp_net`, and runtime symbol support from other NFP code.
- Integration role: this header is the contract between qdisc orchestration (`qdisc.c`) and low-level firmware control helpers declared here (`nfp_abm_ctrl_*`).
- Risks:
  - `NFP_QDISC_UNTRACKED` is a sentinel pointer, so callers must distinguish null vs sentinel vs real node carefully.
  - Threshold/action arrays are sized indirectly by capability fields; mismatches would corrupt control writes.
  - `parent_handle` is documented as unreliable after grafting, so callers should not treat it as authoritative topology.
- Study notes: the offload model is “compile desired qdisc tree into per-band/per-queue thresholds/actions,” with stats stored both current and previously reported to emit deltas back to TC.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/abm/qdisc.c`
- Purpose: implements qdisc tracking, validation, hardware offload compilation, and stats reporting for ABM offload of `mq`, `red`, and `gred`.
- Important symbols/flow:
  - Qdisc lifecycle: `nfp_abm_qdisc_alloc/find/replace/free/destroy/graft`.
  - Offload recomputation: `nfp_abm_qdisc_offload_update()` clears marks, recompiles from `root_qdisc`, updates `offloaded`, resets unconfigured thresholds to `NFP_ABM_LVL_INFINITY`, then refreshes stats.
  - RED/GRED parameter gates: `nfp_abm_red_check_params()` and `nfp_abm_gred_check_params()` reject unsupported harddrop/WRED/GRIO/min-max mismatches/capability gaps.
  - Stats path: `nfp_abm_stats_update_*()`, `nfp_abm_stats_calculate()`, and `nfp_abm_stats_red_calculate()` accumulate hardware counters into TC-visible deltas.
- Dependencies: ABM control helpers from `main.h`, Linux TC qdisc offload structs, `nfp_cpp` logging, radix trees, `ktime_get()`, queue count from `alink`.
- Integration role: this is the policy layer translating Linux qdisc notifications into hardware queue thresholds/actions and back into TC stats APIs.
- Risks:
  - Hardware writes in `nfp_abm_offload_compile_red()` ignore return values from `nfp_abm_ctrl_set_q_lvl/_act()`, so failures only surface indirectly.
  - Stats correctness depends on preserving/back-adjusting backlog fields during offload transitions.
  - `MQ` destruction is special-cased for unregistering devices because kernel notifications are incomplete; that path is fragile by nature.
- Study notes: offload is only valid for very specific qdisc shapes: root `MQ`, children `RED/GRED`, and in plain RED mode no priority mapping and no child under RED.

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

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/bpf/fw.h`
- Purpose: firmware-facing BPF ABI definitions: capability TLVs and control-message wire formats.
- Important symbols/config:
  - Driver-stable register type constants (`NFP_BPF_SCALAR_VALUE`, `NFP_BPF_MAP_VALUE`, etc.) decouple firmware ABI from kernel-internal `enum bpf_reg_type`.
  - `enum bpf_cap_tlv_type` identifies capability records discovered at runtime.
  - `struct nfp_bpf_cap_tlv_*` defines TLV payloads for helper addresses, `adjust_head`, and map limits.
  - Fixed ABIv2 map element sizing constants: `CMSG_MAP_KEY_LW` and `CMSG_MAP_VALUE_LW`.
  - `struct cmsg_req_*` / `cmsg_reply_*` and `struct cmsg_bpf_event` define the BPF control/event protocol.
- Dependencies: Linux integer types, bitops, and CCM header definition.
- Integration role: shared ABI surface between host driver and firmware; `main.c` parses the capability TLVs and `cmsg.c` serializes/deserializes the map/event messages.
- Risks:
  - ABI versioning matters: older firmware uses fixed key/value slots, newer paths allow runtime sizes.
  - `data[]` trailing arrays make message length validation mandatory; callers do perform that validation.
- Study notes: this file is the best starting point for understanding host/firmware contract boundaries before reading higher-level BPF logic.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/bpf/jit.c`
- Purpose: the eBPF-to-NFP microcode JIT. It emits NFP instructions, performs several driver-side optimizations, fixes relocations/branches, and prepares per-vNIC relocated images with ECC.
- Important symbols/flow:
  - Low-level emitters/wrappers: `emit_cmd`, `emit_br`, `emit_immed`, `emit_shf`, `emit_alu`, `emit_mul`, `emit_ld_field`, plus wrappers like `wrp_immed`, `wrp_mov`, `wrp_zext`.
  - Translation callbacks: `instr_cb[256]` maps BPF opcodes to translator handlers (`mov_*`, `mem_ldx*`, `cmp_*`, `call`, `jmp_exit`, etc.).
  - Helper handling: `adjust_head()`, `adjust_tail()`, `map_call_stack_common()`, `nfp_perf_event_output()`, `nfp_queue_select()`.
  - Program assembly: `nfp_translate()` emits intro, per-insn code, outro, prefetch NOPs, then `nfp_fixup_branches()`.
  - Optimizations: register-init elision, negative add/sub normalization, load-mask/load-shift removal, memcpy gather (`nfp_bpf_opt_ldst_gather()`), and packet-read caching (`nfp_bpf_opt_pkt_cache()`).
  - Final relocation: `nfp_bpf_relo_for_vnic()` resolves special branch/immediate relocations and computes instruction ECC via `nfp_bpf_ustore_calc()`.
- Dependencies: heavy use of `main.h` metadata (`nfp_insn_meta`, verifier-derived bounds/types), NFP assembler helpers/macros from `nfp_asm.h`, `nfp_net_ctrl.h`, helper capability addresses in `nfp_app_bpf`, and BPF core opcodes/types.
- Integration role: this is the core compiler backend. `offload.c` prepares an `nfp_prog`, `verifier.c` annotates it, this file optimizes/translates it, and `offload.c` later DMA-loads the relocated image.
- Risks:
  - Correctness depends on verifier metadata and many hand-maintained invariants: stack alignment, shift ranges, branch-delay slot accounting, pseudo-call fixups, and map pointer replacement.
  - Some optimizations are intentionally conservative but still intricate, especially memcpy gathering and packet-cache reuse across control flow.
  - Error handling often records `nfp_prog->error` deep inside emitters; callers must stop promptly, which this file generally does.
- Study notes: read in layers: emitters/wrappers first, then `instr_cb`, then `nfp_translate()`, then the optimization passes. The file is a backend compiler plus lightweight optimizer, not just a serializer.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/bpf/main.c`
- Purpose: registers the NFP eBPF app, parses firmware capability TLVs, manages per-vNIC BPF state, and connects TC/XDP control paths to the offload backend.
- Important symbols/flow:
  - Capability gating: `nfp_net_ebpf_capable()` checks firmware control bit, discovered ABI version, and per-vNIC ABI register.
  - Offload entry points: `nfp_bpf_xdp_offload()`, `nfp_bpf_setup_tc()`, `nfp_bpf_check_mtu()`.
  - Capability parsing: `nfp_bpf_parse_capabilities()` walks `_abi_bpf_capabilities` TLVs and dispatches to parsers for helpers, maps, adjust-head/tail, ABI version, queue select, and multi-entry cmsg.
  - App lifecycle: `nfp_bpf_init()`, `nfp_bpf_start()`, `nfp_bpf_clean()`, plus netdev register/unregister hooks for `bpf_offload_dev`.
  - Exported app descriptor: `app_bpf`.
- Dependencies: NFP runtime symbol mapping, `struct nfp_app_bpf`, control-message MTU helpers from `cmsg.c`, offload backend in `offload.c`, Linux TC/XDP/BPF offload APIs.
- Integration role: top-level glue. It decides whether firmware supports offload, sizes the control channel, instantiates the BPF offload device, and routes incoming control messages/events.
- Risks:
  - ABI version parsing is strict; unsupported versions disable BPF capability.
  - `adjust_head` support is intentionally disabled if min/max do not fit immediate encoding assumptions used by the JIT.
  - TC block support is limited to chain 0, `ETH_P_ALL`, and direct-action classifiers without legacy actions.
- Study notes: capability TLVs drive most feature flags in the rest of the subsystem; understanding these parsers clarifies why later verifier/JIT checks exist.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/bpf/main.h`
- Purpose: central shared header for the BPF offload subsystem, defining driver-private state, per-insn metadata, relocation tags, convenience register aliases, and exported function prototypes.
- Important symbols/config:
  - Relocation scratch field `OP_RELO_TYPE` and `enum nfp_relo_type` define the internal relocation protocol used by the JIT before final per-vNIC fixup.
  - Static register aliases (`stack_reg`, `plen_reg`, `pptr_reg`, `imm_a/b`, `ret_reg`) encode the JIT’s calling/register convention.
  - `struct nfp_app_bpf` stores app-wide capability state, helper addresses, control-message sizing, map accounting, and feature flags.
  - `struct nfp_bpf_map` adds per-offloaded-map cache state and word-level usage tracking.
  - `struct nfp_insn_meta` is the core enriched BPF instruction record used across verification, optimization, and translation.
  - `struct nfp_prog` is the compilation unit: raw/generated code, stack/relocation targets, map records, subprogram metadata, and the instruction list.
- Dependencies: kernel BPF verifier types, rhashtable, skbuff, NFP CCM, NFP assembler helpers, and wire ABI from `fw.h`.
- Integration role: this is the shared schema linking `verifier.c`, `jit.c`, `offload.c`, `cmsg.c`, and `main.c`.
- Risks:
  - `struct nfp_insn_meta` is overloaded through unions; each pipeline stage must interpret the active fields correctly.
  - Many helpers/macros assume the JIT’s fixed register assignment scheme; mismatches would be catastrophic.
- Study notes: this header is the map of the subsystem. Read it before `jit.c` or `verifier.c` to understand the custom metadata carried between phases.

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

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/bpf/verifier.c`
- Purpose: NFP-specific verifier hook layer. It validates helper availability and pointer usage, records per-instruction metadata needed by the JIT, tracks map-value usage modes, and finalizes stack/subprogram information.
- Important symbols/flow:
  - `nfp_bpf_goto_meta()` is the metadata indexer used throughout the pipeline.
  - Helper validation: `nfp_bpf_check_helper_call()` enforces firmware feature availability and argument constraints for adjust-head/tail, map helpers, `get_prandom_u32`, and `perf_event_output`.
  - Pointer/memory validation: `nfp_bpf_check_ptr()`, `nfp_bpf_check_store()`, `nfp_bpf_check_atomic()`, `nfp_bpf_check_stack_access()`.
  - Map usage tracking: `nfp_bpf_map_mark_used*()` and `nfp_bpf_map_update_value_ok()` feed the endian/atomic constraints consumed later in `offload.c`.
  - ALU restrictions: `nfp_bpf_check_alu()` limits mul/div to ranges the JIT/hardware backend can implement.
  - Finalization: `nfp_bpf_finalize()` assigns subprogram indices, computes total stack usage across pseudo-calls, checks firmware stack limit, and records verifier `zext_dst` info into metadata flags.
- Dependencies: kernel verifier state (`bpf_verifier_env`, `bpf_reg_state`, subprog info), BPF capability state from `struct nfp_app_bpf`, and map private state from `main.h`.
- Integration role: this file is the bridge from generic kernel verification to NFP-specific codegen assumptions; it populates the metadata that makes `jit.c` possible.
- Risks:
  - Many rejections are backend-driven rather than semantic-BPF-driven; unsupported but valid eBPF is expected.
  - Stack and pointer-path consistency checks are strict because the JIT assumes stable alignment/offset properties.
  - `perf_event_output` semantics differ on offload, and the code warns about that explicitly.
- Study notes: if a valid BPF program fails offload, this file is usually the first place to inspect; it encodes the hardware/compiler contract.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/ccm.c`
- Purpose: common control-message manager for request/reply firmware communication, including tag allocation, reply matching, timeout handling, and RX queueing.
- Important symbols/flow:
  - Tag management: `nfp_ccm_alloc_tag()`, `nfp_ccm_free_tag()`, with a reuse window capped by `NFP_CCM_TAG_ALLOC_SPAN`.
  - Reply lookup/wait path: `__nfp_ccm_reply()`, `nfp_ccm_reply()`, `nfp_ccm_reply_drop_tag()`, `nfp_ccm_wait_reply()`.
  - End-to-end RPC: `nfp_ccm_communicate()` stamps the CCM header, transmits via `__nfp_app_ctrl_tx()`, waits for a reply, and validates reply type/size.
  - RX path: `nfp_ccm_rx()` validates header length, checks whether a tag is outstanding, queues replies, and wakes waiters.
- Dependencies: `struct nfp_app`, control-channel lock helpers, skb queues, wait queues, CCM header helpers from `ccm.h`.
- Integration role: transport substrate used by BPF control messaging (`bpf/cmsg.c`) and potentially other firmware features sharing the CCM protocol.
- Risks:
  - Reply matching is linear over `ccm->replies`; acceptable for low traffic, but not optimized for heavy parallelism.
  - Timeouts free tags carefully to avoid premature reuse, but late replies can still arrive and get dropped as unsolicited.
  - `nfp_ccm_clean()` only warns on leftover replies; callers must ensure shutdown drains the queue.
- Study notes: this is a thin synchronous RPC layer built on top of an asynchronous control channel.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/ccm.h`
- Purpose: declares the CCM firmware protocol and the common control-message manager interface.
- Important symbols/config:
  - `enum nfp_ccm_type` enumerates request opcodes, including BPF map ops and BPF event delivery.
  - `NFP_CCM_ABI_VERSION` and `NFP_CCM_TYPE_REPLY_BIT` define wire framing.
  - `struct nfp_ccm_hdr` is the 4-byte common message header.
  - Inline helpers `nfp_ccm_get_type()` / `nfp_ccm_get_tag()` decode skb headers.
  - `struct nfp_ccm` contains the outstanding-tag bitmap, allocation cursors, reply queue, and wait queue.
  - Also declares mailbox-oriented CCM helpers (`nfp_ccm_mbox_*`), though their implementation is not shown here.
- Dependencies: bitmap/skbuff/waitqueue kernel APIs plus forward declarations for `nfp_app` and `nfp_net`.
- Integration role: foundational header shared by the generic CCM transport and feature-specific users like the BPF subsystem.
- Risks:
  - Tag space is `u16`; correct allocator discipline is critical because message matching is solely by tag/type.
  - Mailbox APIs are part of the public interface here but not visible in this subset, so behavior must be learned from their implementation elsewhere.
- Study notes: this file defines the minimal host/FW request-reply protocol all higher-level cmsg logic builds on.
