# Research: sources/bpf-next/drivers/infiniband/hw/ionic/ionic_admin.c

Source group: `group-001989-6ace521efa5e`
Grouped report: `Docs/researches/groups/group-001989-6ace521efa5e_research.md`

## `sources/bpf-next/drivers/infiniband/hw/ionic/ionic_admin.c`
- Purpose: admin/event queue infrastructure for the ionic RDMA device, including AQ/CQ/EQ creation, command posting/completion, timeout detection, and fatal reset/flush handling.
- Important symbols/configuration: global `ionic_evt_workq`; `ionic_admin_poll_locked()` is the core engine that consumes admin CQEs, posts queued WRs into the AQ ring, rearms CQs, and handles killed/paused states; watchdog thresholds are encoded by `IONIC_ADMIN_TIMEOUT`, `IONIC_ADMIN_WARN`, and `IONIC_ADMIN_DELAY`; `ionic_kill_rdma_admin()` transitions `ACTIVE -> PAUSED -> KILLED` and resets the RDMA LIF.
- Dependencies: relies on shared queue primitives, CQ/EQ event formats from `ionic_fw.h`, interrupt APIs, workqueues, devcmd reset hooks, and QP/CQ flush helpers defined elsewhere.
- Integration role: this is the control-plane transport for nearly every resource command issued from `ionic_controlpath.c`. It also owns async event delivery plumbing through EQs.
- Risks: very concurrency-heavy: IRQ handlers, workqueues, delayed watchdog polling, admin state machine, and reset paths interact; queue timeout recovery kills the whole RDMA LIF, so command semantics must tolerate teardown-completion; admin wait has three modes with different cleanup guarantees.
- Study notes: understand three rings separately: AQ submission, admin CQ completion, and EQ async notification. The killed/paused behavior is central to safe teardown and error recovery.
