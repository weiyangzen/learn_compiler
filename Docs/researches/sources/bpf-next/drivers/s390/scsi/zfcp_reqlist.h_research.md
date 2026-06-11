# Research: sources/bpf-next/drivers/s390/scsi/zfcp_reqlist.h

Source group: `group-003165-8ccead43cb97`
Grouped report: `Docs/researches/groups/group-003165-8ccead43cb97_research.md`

## `sources/bpf-next/drivers/s390/scsi/zfcp_reqlist.h`
- Purpose: lock-protected hash table for pending `zfcp_fsf_req` objects, keyed by 64-bit `req_id`.
- Important symbols: `ZFCP_REQ_LIST_BUCKETS` fixed at `128`; `struct zfcp_reqlist` holds one `spinlock_t` plus bucketed `list_head`s; `zfcp_reqlist_hash()` is a modulo hash.
- Core operations: `alloc/free`, `find`, `find_rm`, `add`, `move`, and `apply_for_all`. `_zfcp_reqlist_find()` is the unlocked helper; public lookup/removal wrappers take `lock` with `spin_lock_irqsave`.
- Dependencies: Linux list and spinlock primitives, `kzalloc_obj()/kfree()`, and an externally defined `struct zfcp_fsf_req` with `req_id` and `list` fields.
- Integration role: shared request-tracking utility used by zfcp command submission and error-handling paths to locate in-flight FSF requests.
- Risks: `zfcp_reqlist_isempty()` is unlocked, so `zfcp_reqlist_free()` assumes external quiescence; `apply_for_all()` explicitly forbids list mutation while iterating; returned pointers from `find()` are not refcounted and may need higher-level synchronization.
- Study notes: the bucket order optimization in `add()` assumes monotonically increasing request IDs and favors lookup of older requests from list head.
