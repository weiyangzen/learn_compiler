# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/nic0_qpc0_regs.h

Source group: `group-001004-d15ef76d11b2`
Grouped report: `Docs/researches/groups/group-001004-d15ef76d11b2_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/nic0_qpc0_regs.h`
Purpose: auto-generated register map for NIC queue-pair controller (`NIC_QPC`), a much higher-level NIC datapath/control block than the QM.

Important symbols/configuration: request/response QPC cache control and base addresses; error FIFO configuration; gateway data/masks for indirect programming; congestion-control (`CC_*`) tuning tables and thresholds; doorbell FIFO overrides/config; security/privilege doorbell masks; interrupt base/data and cause/mask/enable registers; event/congestion queue bases and indices; explicit QMAN doorbell registers; work-queue base/size/MMU-bypass programming for TX/RX; watchdog/rollback/timeout counters; linear and multi-stride WQE template registers.

Dependencies: independent address map, but clearly integrates with queue managers via `QMAN_DOORBELL` and with host/NIC memory setup via base-address and MMU-bypass registers.

Integration role: controls queue-pair state, event queues, congestion behavior, doorbells, and WQE formatting for the NIC transport engine. It sits above raw queue-manager mechanics and closer to NIC protocol execution.

Risks: large amount of policy state with many indexed tables; programming mistakes could manifest as lost doorbells, bad CQ handling, or congestion instability. Security-sensitive doorbell and privilege registers are visible but not field-decoded here.

Study notes: split the file into domains when reading: QPC caches/errors, gateway/indirect access, CC tuning tables, doorbell FIFO/security, interrupts/event queues, TX/RX WQ setup, then WQE template blocks.
