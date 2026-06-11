# Research: sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k.h

Source group: `group-002483-4dcf9f3d49f1`
Grouped report: `Docs/researches/groups/group-002483-4dcf9f3d49f1_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k.h`
- Purpose: top-level private driver header for `fm10k`; defines core runtime structures, queue/ring layout, flags/state machines, statistics containers, and subsystem function prototypes.
- Important symbols: `struct fm10k_ring`, `struct fm10k_q_vector`, `struct fm10k_intfc`, `struct fm10k_iov_data`, `struct fm10k_macvlan_request`; queue/ring constants such as descriptor limits and ITR defaults; state bits in `enum fm10k_flags_t` and `enum fm10k_state_t`.
- Dependencies: Linux networking/pci headers plus device-specific PF/VF headers. Many types referenced here (`fm10k_hw`, descriptors, mailbox/state helpers) come from other fm10k headers not shown.
- Integration role: this is the shared internal contract across almost every fm10k `.c` file; most driver subsystems hang off `struct fm10k_intfc`, which aggregates queueing, stats, IRQ vectors, SR-IOV, RSS state, deferred work, and locks.
- Notable design points: Tx and Rx rings share one struct with unions for buffer types and stats; q_vectors use flexible-array storage for colocated ring objects; ring features (`RSS`, `QOS`) abstract queue-to-feature mapping.
- Risks: many concurrent subsystems update `fm10k_intfc` using bitmaps, timers, workqueues, RCU, and spinlocks; misuse of state bits or lock ordering would be a primary correctness hazard.
- Study notes: understand `fm10k_intfc` first, then trace how individual modules populate or consume fields such as `ring_feature`, `iov_data`, `rx_pause`, `reta`, `rssrk`, and the service/macvlan work items.
