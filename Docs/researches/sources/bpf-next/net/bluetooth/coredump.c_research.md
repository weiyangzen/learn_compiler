# Research: sources/bpf-next/net/bluetooth/coredump.c

Source group: `group-004030-bdfc26e042e1`
Grouped report: `Docs/researches/groups/group-004030-bdfc26e042e1_research.md`

## `sources/bpf-next/net/bluetooth/coredump.c`
- Purpose: Bluetooth controller devcoredump state machine and buffering logic.
- Important symbols: `hci_devcd_register`, `hci_devcd_init`, `hci_devcd_append`, `hci_devcd_append_pattern`, `hci_devcd_complete`, `hci_devcd_abort`, `hci_devcd_rx`, `hci_devcd_timeout`.
- Dependencies: `struct hci_dev` dump sub-structure, workqueues, skb queues, `dev_coredumpv`, diagnostic receive hook `hci_recv_diag`.
- Integration role: Provides a generic controller-dump framework for HCI drivers: driver registers callbacks, then queues init/data/pattern/complete/abort packets into a workqueue-driven state machine that emits a devcoredump and a diagnostic copy.
- Risks: Buffer sizing is fixed from the initial declared dump size; later copy/memset failures only log debug and continue. State transitions rely on callers serializing through the provided queue/work model. Timeout path cancels RX work and emits partial data.
- Study notes: The design intentionally decouples driver callbacks from dump-state mutation; most public APIs just enqueue typed skbs. The header text in the dump buffer is rewritten with the current state.
