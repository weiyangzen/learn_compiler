# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc1_qm_regs.h

Source group: `group-001011-08abf3d91e42`
Grouped report: `Docs/researches/groups/group-001011-08abf3d91e42_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc1_qm_regs.h`
Purpose: auto-generated MMIO addresses for the `TPC1_QM` queue manager block.

Important symbols/configuration: same sub-blocks as `TPC0_QM`: global control/status, PQ registers (`0xE48060+`), CQ registers (`0xE480B0+`), CP/LDMA/fence/status (`0xE48120+`), and PQ/CQ buffer windows (`0xE48300+`).

Dependencies/integration role: address relocation for the same queue manager design used by other TPC instances. Field-level programming requires masks from a corresponding QM masks header outside this file.

Risks: queue-management code must keep instance base and queue family straight; raw address-only headers provide no guardrails around queue pointer or push descriptor formatting.

Study notes: this header is best understood as a clone of `TPC0_QM` with a new base address, which is useful when checking whether differences are architectural or merely per-instance placement.
