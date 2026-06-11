# Research: sources/bpf-next/drivers/firmware/stratix10-svc.c

Source group: `group-001299-53f6e41f693c`
Grouped report: `Docs/researches/groups/group-001299-53f6e41f693c_research.md`

## `sources/bpf-next/drivers/firmware/stratix10-svc.c`
- Purpose: core Stratix10 secure-service transport layer for synchronous and asynchronous SDM/secure-firmware calls, shared-memory allocation, per-client channels, and child device creation.
- Important symbols: `struct stratix10_svc_controller` owns channels, genpool, SMCCC invoke function, async controller, and global SDM serialization; `svc_normal_to_secure_thread()` maps service commands to Intel SIP SMC IDs and returns `stratix10_svc_cb_data`; async support is centered on `stratix10_svc_async_*()` plus transaction hashing and `(client_id, job_id)` packing macros.
- Dependencies/integration: depends on DT `method = "smc" | "hvc"`, Intel SIP/SMC headers, `gen_pool`, `kfifo`, `kthread`, `ida`, and `hashtable`; probe gets secure-world shared memory, creates the pool, initializes four named channels (`FPGA`, `RSU`, `FCS`, `HWMON`), initializes async support after firmware version check, and instantiates the RSU child platform device.
- Risks/study notes: `stratix10_svc_add_async_client()` behavior does not match its `use_unique_clientid` documentation and appears to reuse the common async channel when the flag says “unique”; `stratix10_svc_free_memory()` corrupts the global list if `kaddr` is not found (`list_del(&svc_data_mem)` on the list head); `stratix10_svc_send()` lazily creates a per-channel worker thread and `stratix10_svc_done()` tears it down after each transaction, so callers rely on strict request/response lifetimes.
