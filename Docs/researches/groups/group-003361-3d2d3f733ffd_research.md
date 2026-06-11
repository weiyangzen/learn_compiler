## `sources/bpf-next/drivers/tee/optee/ffa_abi.c`
- Purpose/integration: FF-A transport backend for OP-TEE; owns FF-A shared-memory handle tracking, param marshaling, yielding-call/RPC loop, protected-memory lend/reclaim, async notification setup, and driver probe/remove for the FF-A secure partition.
- Key symbols/risks/study notes: `shm_rhash` maps `global_id -> tee_shm` under `optee->ffa.mutex`; `optee_ffa_{from,to}_msg_param()` translate `tee_param` to FF-A `fmem`; `optee_ffa_yielding_call()` handles `TEEC_ERROR_BUSY`, RPC resume, and secure-thread queueing; probe gates features via `OPTEE_FFA_*` capability exchange. Watch lifetime/order bugs around `optee_shm_rem_ffa_handle()` before reclaim, reliance on `shm->offset == 0` for argument buffers, and error paths that partially unregister/reclaim protected memory.

## `sources/bpf-next/drivers/tee/optee/notif.c`
- Purpose/integration: Small notification wait/send primitive used by OP-TEE RPC and async-notification paths; lets secure world block on keys without spinning in secure context.
- Key symbols/risks/study notes: `optee_notif_wait()` uses a per-key completion list plus a posted-bit bitmap for early sends; `optee_notif_send()` wakes a waiter or records the key for later; `optee_notif_init()` sizes the bitmap from negotiated max key. Single-waiter-per-key is enforced (`-EBUSY`), so callers must treat duplicate waits as logic bugs.

## `sources/bpf-next/drivers/tee/optee/optee_ffa.h`
- Purpose/integration: FF-A-side ABI contract shared with secure world; defines service IDs, versioning, capability bits, yielding-call semantics, async notification limits, and protected-memory commands.
- Key symbols/risks/study notes: `OPTEE_FFA_{GET_API_VERSION,EXCHANGE_CAPABILITIES,YIELDING_CALL_WITH_ARG,...}` and `OPTEE_FFA_SEC_CAP_*` drive most of `ffa_abi.c`; comments define exact register layout and resume protocol. This header is binary-interface critical: any drift from secure-world definitions breaks interop immediately.

## `sources/bpf-next/drivers/tee/optee/optee_msg.h`
- Purpose/integration: Core OP-TEE message ABI used by both SMC and FF-A transports; defines parameter encodings, `optee_msg_arg`, command IDs, and protected-memory request formats.
- Key symbols/risks/study notes: `struct optee_msg_param_{tmem,rmem,fmem,value}` and `OPTEE_MSG_GET_ARG_SIZE()` underpin all marshaling code; `OPTEE_MSG_ATTR_*` controls conduit-specific interpretation; command set includes session, SHM, async-notif, and protmem operations. Important study point is the distinction between temporary, registered, and FF-A memory references plus the noncontiguous page-list encoding.

## `sources/bpf-next/drivers/tee/optee/optee_private.h`
- Purpose/integration: Internal driver umbrella header; defines `struct optee`, transport-specific substructures, call queue, notification state, supplicant state, revision info, ops vtable, and shared helper prototypes.
- Key symbols/risks/study notes: `struct optee_ops` abstracts SMC vs FF-A; `struct optee_call_queue`, `optee_notif`, and `optee_supp` capture concurrency-sensitive state; inline helpers convert value params and register pairs. This is the structural map for the whole OP-TEE driver, so most implementation files are coupled through it.

## `sources/bpf-next/drivers/tee/optee/optee_rpc_cmd.h`
- Purpose/integration: Declares kernel-handled OP-TEE RPC command numbers and payload conventions for time, notifications, suspend, SHM alloc/free, I2C, and RPMB flows.
- Key symbols/risks/study notes: `OPTEE_RPC_CMD_*`, `OPTEE_RPC_SHM_TYPE_*`, and RPMB/I2C enums are consumed by `rpc.c` and the transport backends’ RPC dispatchers. This is ABI-facing documentation more than logic; mismatched param interpretation would mis-handle secure-world RPCs.

## `sources/bpf-next/drivers/tee/optee/optee_smc.h`
- Purpose/integration: SMC conduit ABI definitions for OP-TEE, including SMCCC call IDs, return codes, capability negotiation, shared-memory cache control, thread count query, async notifications, RPC encoding, and protected-memory config.
- Key symbols/risks/study notes: `OPTEE_SMC_CALL_*`, `OPTEE_SMC_RETURN_*`, `OPTEE_SMC_RPC_FUNC_*`, and `OPTEE_SMC_SEC_CAP_*` drive `smc_abi.c`; register comments define exact transport behavior. It is ABI/binary-tooling critical, especially around registered-arg vs physical-pointer calls and RPC resume state preservation.

## `sources/bpf-next/drivers/tee/optee/optee_trace.h`
- Purpose/integration: Tracepoint definitions around low-level secure monitor invocations for SMC transport debugging/perf analysis.
- Key symbols/risks/study notes: `TRACE_EVENT(optee_invoke_fn_begin/end)` snapshots the 8 input args and 4 SMCCC return registers; used only when `CREATE_TRACE_POINTS` is set in `smc_abi.c`. Safe but transport-specific; useful for reconstructing failing SMC exchanges without modifying the hot path.

## `sources/bpf-next/drivers/tee/optee/protmem.c`
- Purpose/integration: Implements dynamic protected-memory pool management on top of OP-TEE protected-memory commands and `gen_pool`, exposing a `tee_protmem_pool` to the TEE core.
- Key symbols/risks/study notes: `optee_protmem_dyn_pool`, `init_dyn_protmem()`, `get_protmem_config()`, and `optee_protmem_alloc_dyn_pool()` negotiate requirements, lend memory, and suballocate physically protected regions. Risks are around refcounted lazy init/teardown, `min_size / PAGE_SIZE` truncation assumptions, and the explicit TODO that the kernel mapping should be unmapped before lending.

## `sources/bpf-next/drivers/tee/optee/rpc.c`
- Purpose/integration: Common RPC dispatcher for OP-TEE, serving kernel-side commands directly or forwarding unsupported/supplicant-owned work to tee-supplicant.
- Key symbols/risks/study notes: Handles time, notification wait/send, sleep, optional I2C, supplicant SHM alloc/free helpers, and optional in-kernel RPMB routing via `rpmb_dev`; entry point is `optee_rpc_cmd()`. Watch parameter validation carefully: most handlers treat any shape mismatch as `TEEC_ERROR_BAD_PARAMETERS`, and RPMB routing correctness depends on `optee->in_kernel_rpmb_routing`.

## `sources/bpf-next/drivers/tee/optee/smc_abi.c`
- Purpose/integration: Full SMC transport backend for OP-TEE; implements param marshaling, SHM registration, RPC processing, secure-call scheduling, async IRQ handling, firmware-load fallback, and platform-driver probe/remove.
- Key symbols/risks/study notes: `optee_smc_do_call_with_arg()` is the core RPC loop; `optee_{enable,disable}_shm_cache()` manage secure-world SHM caching; `optee_fill_pages_list()` builds noncontiguous TMEM lists; probe negotiates capabilities to choose dynamic vs reserved SHM and async-notif mode. High-risk areas are cache cleanup across kexec, callback/RPC resume state, per-CPU IRQ setup, and mixed registered/unregistered SHM argument handling.

## `sources/bpf-next/drivers/tee/optee/supp.c`
- Purpose/integration: Synchronization layer for tee-supplicant requests and responses; bridges kernel RPC producers with a privileged userspace consumer.
- Key symbols/risks/study notes: `optee_supp_thrd_req()` queues a request and blocks killably; `optee_supp_recv()` hands queued work to supplicant, optionally asynchronously via a meta parameter carrying request ID; `optee_supp_send()` copies back only output/inout fields and completes the requester. Main study point is request ownership/state across `reqs`, `idr`, `req_id`, and teardown via `optee_supp_release()`.

## `sources/bpf-next/drivers/tee/qcomtee/Kconfig`
- Purpose/integration: Build-time switch for Qualcomm TEE support.
- Key symbols/risks/study notes: `CONFIG_QCOMTEE` depends on Qualcomm arch or `COMPILE_TEST`, forbids big-endian, and selects `QCOM_SCM` plus `QCOM_TZMEM_MODE_SHMBRIDGE`. This shows the transport is SCM-based and expects a specific TZ memory-sharing mode.

## `sources/bpf-next/drivers/tee/qcomtee/Makefile`
- Purpose/integration: Object list for the Qualcomm TEE driver module.
- Key symbols/risks/study notes: `qcomtee.o` is composed from `async.o`, `call.o`, `core.o`, `mem_obj.o`, `primordial_obj.o`, `shm.o`, and `user_obj.o`. Good study cue: the design is split between transport/marshaling, object lifecycle, memory objects, primordial services, and userspace callback objects.

## `sources/bpf-next/drivers/tee/qcomtee/async.c`
- Purpose/integration: Parses and executes asynchronous messages piggybacked in the outbound QTEE buffer, currently for batched object-release requests.
- Key symbols/risks/study notes: `qcomtee_get_async_buffer()` finds the unused tail after callback payloads; `qcomtee_fetch_async_reqs()` walks versioned `qcomtee_async_msg_hdr` records and currently dispatches only `QCOMTEE_MSG_OBJECT_OP_RELEASE` through `async_release()`. Version-major mismatch or malformed messages are fatal to parsing, after which the whole async area is zeroed to avoid replay loops.

## `sources/bpf-next/drivers/tee/qcomtee/call.c`
- Purpose/integration: TEE-core-facing call layer for QCOMTEE; validates object-invoke parameters, translates `tee_param` <-> internal `qcomtee_arg`, manages per-context QTEE object IDs, and implements supplicant request ingress/egress.
- Key symbols/risks/study notes: `qcomtee_object_invoke()` is the main entry, with helpers for context object tables, OBJREF conversions, parameter shape checks, and root-object restrictions; `qcomtee_supp_recv/send()` are the QTEE-side supplicant API. Important risks are object lifetime across async release, correct double-get/double-put rules for callback objects, and strict limits of 64 total args / 16 per type.

## `sources/bpf-next/drivers/tee/qcomtee/core.c`
- Purpose/integration: Core QCOMTEE object runtime and message marshaling engine; manages kernel/QTEE object identities, refcounting, callback invocation loops, async release workqueue, and SCM-based transport exchange.
- Key symbols/risks/study notes: `qcomtee_object_do_invoke_internal()` is the central direct-invoke/callback loop; `qcomtee_prepare_msg()`, `qcomtee_update_args()`, `qcomtee_prepare_args()`, and `qcomtee_update_msg()` serialize/deserialize buffer/object args; `qcomtee_object_release()` may asynchronously queue remote `RELEASE`. The tricky parts are ownership transfer of callback objects to QTEE, RCU-protected object lookup, and retry semantics when async remote release fails.

## `sources/bpf-next/drivers/tee/qcomtee/mem_obj.c`
- Purpose/integration: Wraps `tee_shm` handles as QCOMTEE callback objects so QTEE can request privileged mapping through the primordial object.
- Key symbols/risks/study notes: `struct qcomtee_mem_object` stores `tee_shm`, `paddr`, and `size`; `qcomtee_memobj_param_to_object()` resolves an OBJREF ID to a `tee_shm` and builds a callback object; `qcomtee_mem_object_map()` reuses the object as the returned mapping object and reports RW permissions. Security-relevant note from comments: mapping is intentionally only exposed via the primordial object to prevent user-crafted fake physical mappings.

## `sources/bpf-next/drivers/tee/qcomtee/primordial_obj.c`
- Purpose/integration: Defines the static privileged callback object exposed to QTEE for kernel-native services: map region, yield, and sleep.
- Key symbols/risks/study notes: `qcomtee_primordial_obj_dispatch()` validates op-specific argument layouts, calls `qcomtee_mem_object_map()` for mapping, and arranges cleanup via `oic->data`; `qcomtee_primordial_obj_notify()` drops the returned mapping object if callback submission failed. This is a privileged escape hatch, so argument validation here is security-sensitive.

## `sources/bpf-next/drivers/tee/qcomtee/qcomtee.h`
- Purpose/integration: Internal umbrella header for the Qualcomm TEE driver; defines top-level driver/context structures plus cross-file prototypes for async handling, object conversion, memory objects, and user-object request plumbing.
- Key symbols/risks/study notes: `struct qcomtee` holds the teedev, pool, driver-private context, async workqueue, exported-object xarray, and QTEE version; `struct qcomtee_context_data` carries per-client object/request tables. This header makes the driver’s architecture clear: object-centric invocation with separate user, memory, and primordial object families.

## `sources/bpf-next/drivers/tee/qcomtee/qcomtee_msg.h`
- Purpose/integration: QCOMTEE transport ABI definition for direct invoke, callback, and async message layouts, argument counting/iteration helpers, object ID namespace rules, and transport error mapping.
- Key symbols/risks/study notes: `struct qcomtee_msg_object_invoke`, `struct qcomtee_msg_callback`, `union qcomtee_msg_arg`, `QCOMTEE_MSG_OBJECT_NS_BIT`, and count-field helpers are used throughout `core.c` and `async.c`; `qcomtee_msg_set_result()` translates Linux errno-like failures to protocol error codes. This is the binary contract for SCM payloads, so count encoding and buffer offset alignment are especially important to study.
