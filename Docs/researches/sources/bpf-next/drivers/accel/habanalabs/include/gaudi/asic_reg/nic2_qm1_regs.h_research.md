# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nic2_qm1_regs.h

Source group: `group-000993-f7563107bbca`
Grouped report: `Docs/researches/groups/group-000993-f7563107bbca_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nic2_qm1_regs.h`
Purpose: register-address definition header for `NIC2_QM1`, auto-generated from hardware data and marked non-editable.

Important symbols/configuration: same macro taxonomy as every QMAN instance: global config/protection/status, four producer queues, five completion queues, five CP contexts with message bases/fences/barriers/debug, thirty-two arbitration credit entries, then CGM/local-range/rate-limit/cache/APB/error support. The address base is `0xD62000`, preserving the same relative offsets as `NIC2_QM0`.

Dependencies/integration role: serves as instance-specific address plumbing for MMIO code. Any shared QMAN programming logic can target `NIC2_QM1` by binding to this macro set.

Risks/study notes: the lack of abstractions means the header is stable as data but brittle in use; mixing `NIC2_QM0` and `NIC2_QM1` macros would still compile. The repeated pattern suggests the real semantic study target is the common QMAN programming model, while this file is just one address instantiation of it.
