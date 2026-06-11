# Research: sources/bpf-next/sound/soc/sof/intel/cnl.c

Source group: `group-004388-eca1bcffaa44`
Grouped report: `Docs/researches/groups/group-004388-eca1bcffaa44_research.md`

## `sources/bpf-next/sound/soc/sof/intel/cnl.c`
- Purpose: Cannonlake-class HDA IPC specialization supporting both IPC3 and IPC4, plus JasperLake’s special reuse of Cannonlake ops.
- Important symbols: IPC threads `cnl_ipc_irq_thread` and `cnl_ipc4_irq_thread`; send paths `cnl_ipc_send_msg` and `cnl_ipc4_send_msg`; debug dumps `cnl_ipc_dump`/`cnl_ipc4_dump`; global mutable ops `sof_cnl_ops`; init hook `sof_cnl_ops_init`; chip descriptors `cnl_chip_info` and `jsl_chip_info`.
- Dependencies: built on shared HDA/common IPC helpers, IPC4 message structs, tracepoints, and `struct sof_intel_hda_dev` delayed-send state.
- Integration role: this is the main sideband-IPC implementation for cAVS 1.8+/2.0 HDA platforms, overriding only the transport/power-state parts while inheriting most shared HDA behavior.
- Risks/study notes: both IPC generations use delayed retransmit via `delayed_ipc_tx_msg` when TX is busy; compact IPC compression exists only for `PM_GATE`; JasperLake is intentionally described here, not in `icl.c`, due to different core-count/power-up assumptions.
