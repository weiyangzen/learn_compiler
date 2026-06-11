# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc2_qm_regs.h

Source group: `group-001011-08abf3d91e42`
Grouped report: `Docs/researches/groups/group-001011-08abf3d91e42_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc2_qm_regs.h`
Purpose: auto-generated MMIO addresses for the `TPC2_QM` queue manager block.

Important symbols/configuration: identical register families to `TPC0/1_QM`: global config/status, PQ submit path, CQ completion path, CP message/LDMA/fence support, and PQ/CQ buffer readback windows.

Dependencies/integration role: address companion for queue-management code targeting TPC2. No field masks are included here.

Risks: queue-family and instance confusion remain the main operational risk; address-only headers encourage magic-number-style usage unless wrapped by higher-level abstractions.

Study notes: another strong example of hardware replication by base-offset translation rather than per-instance layout changes.
