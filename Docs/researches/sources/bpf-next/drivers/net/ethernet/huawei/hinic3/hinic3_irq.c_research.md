# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_irq.c

Source group: `group-002471-765f9ab20320`
Grouped report: `Docs/researches/groups/group-002471-765f9ab20320_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_irq.c`
Implements TX/RX queue interrupt setup, NAPI polling, DIM-based adaptive moderation, IRQ affinity hints, and MSI-X enable/disable handling for datapath queues. Important functions are `hinic3_poll`, `qp_irq`, `hinic3_request_irq`, `hinic3_qps_irq_init`, and `hinic3_rx_dim_work`; dependencies include RX/TX pollers, hw comm interrupt config, hwif MSI-X helpers, and Linux DIM/NAPI APIs. It integrates queue resources from NIC I/O with runtime interrupt moderation. Risks include error-path cleanup ordering, dependence on `adaptive_rx_coal` and queue ownership wiring, and no explicit locking around `total_events`; study note: this file is datapath IRQ logic, distinct from AEQ/CEQ control-plane interrupts.
