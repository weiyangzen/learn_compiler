# Research: sources/bpf-next/include/rdma/rdma_vt.h

Source group: `group-003843-6f20bc42aec9`
Grouped report: `Docs/researches/groups/group-003843-6f20bc42aec9_research.md`

## `sources/bpf-next/include/rdma/rdma_vt.h`
- Purpose: core public interface for `rdmavt`, the shared verbs implementation layer used by some software/host drivers.
- Important symbols: `struct rvt_ibport`, `rvt_driver_params`, `rvt_ucontext`, `rvt_pd`, `rvt_ah`, `rvt_mmap_info`, `rvt_wss`, `rvt_driver_provided`, `rvt_dev_info`, plus helper conversions and registration APIs (`rvt_alloc_device`, `rvt_register_device`, etc.).
- Dependencies: Linux locking/list/hash primitives plus `ib_verbs.h`, `ib_mad.h`, and `rdmavt_mr.h`.
- Integration role: `rvt_dev_info` embeds `struct ib_device` first and adds shared RDMA core behavior, resource accounting, QP/CQ/MR infrastructure, port state, and a rich callback table for driver-specific pieces. Low-level drivers populate `dparms`, `driver_f`, and per-port data, then register through rdmavt.
- Risks: this is a split-responsibility framework. Correctness depends on clear ownership between rdmavt generic code and driver callbacks, especially in send scheduling, QP modification, port querying, and user mmap/context paths.
- Study notes: start with `rvt_driver_provided`; it tells you exactly what a hardware-specific client must supply or may override. `rvt_dev_info` then shows the generic state rdmavt owns.
