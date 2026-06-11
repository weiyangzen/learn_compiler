# Research: sources/bpf-next/drivers/tee/optee/supp.c

Source group: `group-003361-3d2d3f733ffd`
Grouped report: `Docs/researches/groups/group-003361-3d2d3f733ffd_research.md`

## `sources/bpf-next/drivers/tee/optee/supp.c`
- Purpose/integration: Synchronization layer for tee-supplicant requests and responses; bridges kernel RPC producers with a privileged userspace consumer.
- Key symbols/risks/study notes: `optee_supp_thrd_req()` queues a request and blocks killably; `optee_supp_recv()` hands queued work to supplicant, optionally asynchronously via a meta parameter carrying request ID; `optee_supp_send()` copies back only output/inout fields and completes the requester. Main study point is request ownership/state across `reqs`, `idr`, `req_id`, and teardown via `optee_supp_release()`.
