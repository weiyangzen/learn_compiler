# Research: sources/bpf-next/net/sunrpc/xprtrdma/svc_rdma.c

Source group: `group-004147-2e8f4d026aa8`
Grouped report: `Docs/researches/groups/group-004147-2e8f4d026aa8_research.md`

## `sources/bpf-next/net/sunrpc/xprtrdma/svc_rdma.c`
- Purpose: server-side module init/exit and sysctl/statistics plumbing for the RPC/RDMA service transport.
- Important symbols/configuration:
  - Global tunables: `svcrdma_ord`, `svcrdma_max_requests`, `svcrdma_max_bc_requests`, `svcrdma_max_req_size`.
  - Per-CPU counters: `svcrdma_stat_read`, `svcrdma_stat_recv`, `svcrdma_stat_sq_starve`, `svcrdma_stat_write`.
  - `svcrdma_parm_table[]` exposes `/proc/sys/sunrpc/svc_rdma/*`.
  - `svc_rdma_init()` allocates the workqueue `svcrdma_wq`, initializes sysctls/counters, and registers `svc_rdma_class`.
  - `svc_rdma_cleanup()` unregisters transport class, tears down sysctls/counters, and destroys the workqueue.
- Dependencies:
  - Sysctl core (`proc_dointvec_minmax`, `register_sysctl`), percpu counters, workqueue API, and SUNRPC service registration (`svc_reg_xprt_class`).
- Integration role:
  - Provides global configuration and async execution infrastructure used by the rest of the server RDMA transport, especially deferred context cleanup paths in send/read-write code.
- Risks / constraints:
  - Init/unwind ordering matters: counter init failures unwind partially initialized state manually.
  - Stats named `rdma_stat_rq_*` / `sq_*` placeholders are effectively unused compatibility knobs backed by fixed zero bounds.
- Study notes:
  - This file is mostly control-plane setup, not protocol logic.
  - Keep `svcrdma_wq` in mind; later files queue async cleanup/release work onto it.
