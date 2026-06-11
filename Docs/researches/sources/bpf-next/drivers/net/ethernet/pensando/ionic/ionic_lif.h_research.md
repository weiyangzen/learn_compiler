# Research: sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_lif.h

Source group: `group-002611-8c6b32fd7e3e`
Grouped report: `Docs/researches/groups/group-002611-8c6b32fd7e3e_research.md`

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_lif.h`
- Purpose: shared declarations for the LIF implementation. It defines the main software state objects (`ionic_lif`, `ionic_qcq`, `ionic_phc`), queue/stat flag bits, queue-parameter helpers, and public function prototypes used across the driver.
- Important symbols/configuration: `struct ionic_qcq` bundles queue/CQ/SG DMA state, CMB mapping, interrupt info, NAPI, and DIM state. `struct ionic_lif` is the central per-netdev state holder, including queue arrays, RSS tables, rx filter state, PHC, XDP program pointer, coalescing settings, and bitmap flags (`enum ionic_lif_state_flags`). `struct ionic_queue_params` plus `ionic_init_queue_params` / `ionic_set_queue_params` define the reconfiguration surface.
- Dependencies/integration role: bridges ABI-level queue/feature definitions from `ionic_if.h`/`ionic_api.h` into higher-level driver state. It also exposes the PHC API conditionally via `CONFIG_PTP_1588_CLOCK`, letting the rest of the driver compile with stubs when PTP is disabled.
- Risks: bitmap flags encode much of the LIF state machine; incorrect transitions can break reset recovery, split-interrupt mode, or CMB usage. The inline conversion `ionic_coal_usec_to_hw` depends on device identity coefficients and silently returns 0 on invalid firmware values. Public structure layout is internal but broadly consumed within the driver, so field changes have large local blast radius.
- Study notes: this is the best map of “what state exists.” Read it before `ionic_lif.c` to understand ownership boundaries: adminq vs tx/rx queues, persistent config vs runtime queue state, and where PHC/XDP/RSS data lives.
