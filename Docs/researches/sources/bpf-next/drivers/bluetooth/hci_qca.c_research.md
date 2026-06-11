# Research: sources/bpf-next/drivers/bluetooth/hci_qca.c

Source group: `group-001076-254c3f45bf81`
Grouped report: `Docs/researches/groups/group-001076-254c3f45bf81_research.md`

## `sources/bpf-next/drivers/bluetooth/hci_qca.c`
- Purpose: Qualcomm HCI UART driver with HCI_IBS in-band sleep, power sequencing, firmware/rampatch setup, crash-triggered memdump collection, serdev integration, and SoC-specific bring-up paths.
- Important symbols/config: `struct qca_data` tracks IBS states, timers, workqueue, memdump state, counters, and flags; `struct qca_serdev` holds GPIO/clock/power/firmware data; `qca_setup()` is the main init flow; `qca_recv_pkts[]` adds IBS packets on top of H4; OF/ACPI tables bind many QCA/WCN variants; `qca_device_data` tables encode regulator loads and capability quirks.
- Dependencies/integration: uses `hci_uart` protocol hooks, serdev, pwrseq/regulator/clk/gpio APIs, devcoredump, and helper APIs declared in `btqca.h`; allocates HCI quirks and callbacks (`hw_error`, `reset`, `wakeup`, BDADDR setter, HFP offload hooks) onto `hdev`.
- Risks/study notes: this file is largely a concurrency/state-machine driver; correctness depends on lock ordering, timer/workqueue interplay, and flag transitions around suspend/SSR/memdump; baudrate switching has SoC-specific timing and event-drop handling; error paths are complex and retry-heavy, so setup/power-off symmetry is worth tracing carefully.
