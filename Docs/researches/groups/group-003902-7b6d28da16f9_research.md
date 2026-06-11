## `sources/bpf-next/kernel/bpf/cpumask.c`
- Purpose: exposes a refcounted `struct bpf_cpumask` plus cpumask query/mutation kfuncs to BPF programs.
- Important symbols: `struct bpf_cpumask`, `bpf_cpumask_ma`, `bpf_cpumask_create/acquire/release`, `bpf_cpumask_populate`, `cpumask_kfunc_btf_ids`, `cpumask_kfunc_init`.
- Configuration/details: embeds `cpumask_t` directly instead of `cpumask_var_t` to keep verifier-visible layout stable across `CONFIG_CPUMASK_OFFSTACK`; `BUILD_BUG_ON` enforces `cpumask` at offset 0 so the wrapper can be cast to `struct cpumask`.
- Dependencies: Linux cpumask helpers, `bpf_mem_alloc` for non-blocking allocation and RCU-safe free, BTF kfunc registration, refcounting.
- Integration role: registers kfunc sets for tracing, struct_ops, and syscall BPF program types, and registers a destructor kfunc for `struct bpf_cpumask` kptrs.
- Risks: lifetime is entirely refcount-driven; misuse of acquire/release would leak or prematurely free. CPU-indexed mutators silently ignore `cpu >= nr_cpu_ids`. `bpf_cpumask_populate()` rejects undersized buffers and may reject unaligned input on arches without efficient unaligned access.
- Study notes: this file is mostly a verifier-safe wrapper layer over existing cpumask APIs, with the main design work in object layout, trusted-pointer expectations, and BTF metadata.

## `sources/bpf-next/kernel/bpf/crypto.c`
- Purpose: defines BPF-managed crypto contexts and encrypt/decrypt kfuncs, plus an internal registry for pluggable crypto “types”.
- Important symbols: `struct bpf_crypto_params`, `struct bpf_crypto_ctx`, `bpf_crypto_register_type/unregister_type`, `bpf_crypto_ctx_create/acquire/release`, `bpf_crypto_encrypt/decrypt`, `bpf_crypto_crypt`.
- Configuration/details: `bpf_crypto_ctx_create()` requires `params__sz == sizeof(struct bpf_crypto_params)`, zeroed `reserved[]`, valid `key_len`, supported `type/algo`, and consistent `authsize` vs `type->setauthsize`. Creation is marked `KF_SLEEPABLE`.
- Dependencies: `struct bpf_crypto_type` callbacks from `<linux/bpf_crypto.h>`, module refcounting via `try_module_get/module_put`, dynptr internals, RCU, kernel crypto API.
- Integration role: separates “init” kfuncs (context create/acquire/release) from datapath kfuncs (encrypt/decrypt). Encryption/decryption is registered for `SCHED_CLS`, `SCHED_ACT`, and `XDP`; creation is registered only for `SYSCALL`.
- Risks: context creation can fail for many policy reasons and returns details only through `*err`. `bpf_crypto_ctx_acquire()` can return `NULL` on a dead object. `bpf_crypto_crypt()` rejects readonly dst dynptrs, length mismatches, and wrong `siv` length (`ivsize + statesize`).
- Study notes: the core pattern is “module-pinned algorithm type + refcounted context + dynptr-backed IO”. The include of `bpf_mem_alloc.h` is visible but this implementation uses `kzalloc_obj/kfree` plus RCU, not the cpumask-style allocator.

## `sources/bpf-next/kernel/bpf/devmap.c`
- Purpose: implements `BPF_MAP_TYPE_DEVMAP` and `BPF_MAP_TYPE_DEVMAP_HASH`, the backend for XDP redirect and broadcast/exclude-ingress fanout.
- Important symbols: `struct xdp_dev_bulk_queue`, `struct bpf_dtab_netdev`, `struct bpf_dtab`, `dev_map_alloc/free`, `dev_map_update_elem`, `dev_map_redirect`, `dev_map_enqueue_multi`, `dev_map_notification`.
- Configuration/details: value sizes are restricted to `ifindex` alone or `ifindex + prog fd`; hash devmaps require `max_entries` safe for `roundup_pow_of_two()`. Maps are forced `BPF_F_RDONLY_PROG` because lookup returns direct pointers to stored values.
- Dependencies: XDP frame/buff helpers, netdevice notifiers, RCU, per-CPU bulk queues, optional attached XDP programs (`BPF_XDP_DEVMAP`), `__bpf_xdp_redirect_map()`.
- Integration role: control plane uses `xchg()/cmpxchg()` plus RCU so datapath lookups remain lockless. Datapath batches per-device TX via `xdp_bulkq`, and map ops publish redirect callbacks through `dev_map_ops` / `dev_map_hash_ops`.
- Risks: correctness depends on flush discipline from drivers (`xdp_do_flush()`/NAPI comments are central). Netdevice unregister races are handled carefully but are subtle. Broadcast/multi-redirect paths clone frames/skbs for all-but-last target and can fail with allocation errors.
- Study notes: separate the code mentally into three layers: map storage/update, XDP enqueue/flush datapath, and netdevice lifecycle cleanup.

## `sources/bpf-next/kernel/bpf/disasm.c`
- Purpose: pretty-printer for BPF instructions, used by disassembly/debugging paths.
- Important symbols: `func_id_str`, `func_id_name()`, opcode-string tables, `print_bpf_insn()`, helpers such as `is_sdiv_smod()`, `is_movsx()`, `is_addr_space_cast()`, `is_mov_percpu_addr()`.
- Configuration/details: understands internal/non-UAPI encodings such as `BPF_NOSPEC`, `BPF_ADDR_SPACE_CAST`, pseudo calls, pseudo kfunc calls, `gotox`, `may_goto`, probe atomic forms, and signed divide/mod markers via `insn->off == 1`.
- Dependencies: `struct bpf_insn_cbs` callbacks from `disasm.h`; `linux/bpf.h` opcode macros; optional symbol/imm reverse-mapping supplied by callers.
- Integration role: converts raw instructions into stable textual form for verifier/JIT/debug output. `allow_ptr_leaks` controls whether immediate pointer-like constants are printed or zeroed.
- Risks: assumes the second half of `ldimm64` is accessible when printing that instruction. Unknown or unsupported encodings print `BUG_*`, which is useful diagnostically but signals table/decoder drift.
- Study notes: this file is a decoder table plus formatting logic; many odd branches correspond to verifier/JIT-only instruction forms rather than user-visible ISA.

## `sources/bpf-next/kernel/bpf/disasm.h`
- Purpose: public interface for the local BPF disassembler/printer.
- Important symbols: `func_id_name()`, `bpf_insn_print_t`, `bpf_insn_revmap_call_t`, `bpf_insn_print_imm_t`, `struct bpf_insn_cbs`, `print_bpf_insn()`.
- Dependencies: kernel builds use kernel headers; non-kernel builds also pull in `stdio.h` and `string.h`, so the interface is usable from tools-side code too.
- Integration role: caller supplies print and optional reverse-mapping callbacks through `bpf_insn_cbs`; `disasm.c` implements the behavior.
- Risks: callbacks must match expected semantics; `cb_print` is effectively required.
- Study notes: the header is intentionally small and decouples decoding from output destination and symbol resolution.

## `sources/bpf-next/kernel/bpf/dispatcher.c`
- Purpose: manages a small direct-call dispatcher for BPF programs to avoid indirect-call/retpoline overhead.
- Important symbols: `bpf_dispatcher_find_prog/free`, `bpf_dispatcher_add_prog/remove_prog`, `arch_prepare_bpf_dispatcher()`, `bpf_dispatcher_prepare/update`, `bpf_dispatcher_change_prog()`.
- Configuration/details: dispatcher capacity is bounded by `BPF_DISPATCHER_MAX`; code images are double-buffered in two half-pages, flipping `image_off` between updates.
- Dependencies: arch-specific code generation via weak `arch_prepare_bpf_dispatcher()`, executable memory helpers, `static_call` update macro `__BPF_DISPATCHER_UPDATE`, RCU for safe image reuse.
- Integration role: clients ask to replace one program with another; the dispatcher updates its slot table, regenerates machine code, swaps the active target, then waits for preexisting callers to drain.
- Risks: if arch preparation or text copy fails, update silently aborts and the old dispatcher remains active. Reference counts on `struct bpf_prog` are managed per slot user count, so slot-sharing semantics matter.
- Study notes: the design is “slot table + generated branch fanout + RCU-protected double buffer”; read `bpf_dispatcher_update()` first.

## `sources/bpf-next/kernel/bpf/dmabuf_iter.c`
- Purpose: implements a BPF iterator target over `struct dma_buf` objects and also exposes a kfunc-style iterator state object.
- Important symbols: `struct dmabuf_iter_priv`, `dmabuf_iter_seq_*`, `struct bpf_iter__dmabuf`, `bpf_dmabuf_reg_info`, `bpf_iter_dmabuf_new/next/destroy`.
- Configuration/details: iterator target name is `"dmabuf"` and advertises `BPF_ITER_RESCHED`. `dmabuf_iter_priv->dmabuf` preserves a ref across `seq_stop()`/resume boundaries.
- Dependencies: dma-buf core iteration helpers, seq_file, generic BPF iterator registration, BTF ID for `struct dma_buf`.
- Integration role: supports both seq-file based iterator programs and explicit iterator-state use from BPF via opaque `struct bpf_iter_dmabuf` / kernel-side `struct bpf_iter_dmabuf_kern`.
- Risks: `dmabuf_iter_seq_fini()` must drop a saved reference if iteration is abandoned after `stop`. `bpf_iter_dmabuf_destroy()` is required to release a live iterator-held buffer. The visible snippet defines kfuncs but does not show their BTF registration site.
- Study notes: the file is a good example of iterator state split into user-visible opaque storage and kernel-private typed storage.

## `sources/bpf-next/kernel/bpf/fixups.c`
- Purpose: central post-verification rewrite pipeline for BPF programs: patch instructions, adjust metadata, convert context access, prepare JIT subprograms, inline helpers, and strip dead code/NOPs.
- Important symbols: `bpf_patch_insn_data()`, `adjust_*` helpers, `bpf_opt_remove_dead_code()`, `bpf_convert_ctx_accesses()`, `jit_subprogs()/bpf_jit_subprogs()`, `bpf_fixup_call_args()`, `bpf_do_misc_fixups()`, `inline_bpf_loop()`, `bpf_remove_fastcall_spills_fills()`.
- Configuration/details: behavior branches heavily on JIT capability (`bpf_jit_needs_zext`, `bpf_jit_supports_*`, `CONFIG_BPF_JIT_ALWAYS_ON`), program type/attach type, exception support, and verifier aux annotations (`zext_dst`, `nospec`, `alu_state`, `ptr_type`, loop inline state).
- Dependencies: verifier state (`bpf_verifier_env`), BTF/kfunc tables, JIT backends, perf/XDP helpers, program-type-specific ctx conversion callbacks, line info and poke descriptor machinery.
- Integration role: this is the bridge between verifier analysis and executable form. It keeps instruction stream, aux data, subprog starts, line info, and JIT poke metadata in sync while rewriting the program.
- Risks: offset/accounting bugs here are high impact because every patch must update multiple parallel structures consistently. JIT fallback is intentionally restricted: non-JITed programs cannot keep kfunc calls, stack args, callbacks, or some bpf-to-bpf/tail-call combinations.
- Study notes: read in layers: metadata-adjust helpers first, then small optimizers, then `bpf_convert_ctx_accesses()`, then `bpf_do_misc_fixups()`, then `jit_subprogs()`. The recurring pattern is “patch instructions, then adjust every index-bearing side table”.

## `sources/bpf-next/kernel/bpf/hashtab.c`
- Purpose: implements BPF hash-map families: regular hash, LRU hash, per-CPU hash, LRU per-CPU hash, hash-of-maps, batch ops, iterators, and JIT lookup inlining.
- Important symbols: `struct bpf_htab`, `struct htab_elem`, `struct bucket`, `htab_map_alloc_check/alloc/free`, `__htab_map_lookup_elem`, `htab_map_gen_lookup`, `htab_map_update_elem`, LRU/percpu variants, batch lookup/delete helpers, iterator support, `htab_*_map_ops`.
- Configuration/details: flags are constrained by `HTAB_CREATE_FLAG_MASK`; LRU requires prealloc; `BPF_F_NO_COMMON_LRU` is only valid on LRU maps; `BPF_F_ZERO_SEED` is admin-gated; per-CPU value size is bounded by `PCPU_MIN_UNIT_SIZE`.
- Dependencies: RCU nulls lists, raw rqspinlocks for bucket locking, `bpf_mem_alloc` for non-prealloc maps, `pcpu_freelist` and `bpf_lru`, BTF record destructors, map-in-map fd translation, seq-file iterators.
- Integration role: exposes multiple `bpf_map_ops` tables tailored to map flavor, including specialized JIT lookup generators and per-flavor lookup/update/delete semantics. Also provides user batch APIs and BPF iterator traversal over map contents.
- Risks: locking/lifetime rules are subtle, especially with RT constraints, LRU lock ordering, and user-copy outside RCU sections. Prealloc and non-prealloc paths differ materially. Per-CPU maps have special copy/initialization semantics. Map-of-maps updates must balance fd-derived inner map refs correctly.
- Study notes: keep four axes separate while reading: prealloc vs dynamic allocation, plain vs LRU eviction, global vs per-CPU values, and scalar values vs inner-map pointers. The map-op tables at the bottom are a useful index into the variant-specific behavior.
