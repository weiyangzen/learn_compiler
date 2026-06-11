# Research: sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_common.h

Source group: `group-001987-379539306561`
Grouped report: `Docs/researches/groups/group-001987-379539306561_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_common.h`
Purpose: common MMIO/register-field helpers and register-offset definitions.

Important symbols: `roce_write/read`, `roce_raw_write`, endian-aware field get/set macros, and structured bitfield helpers `hr_reg_enable/clear/write/read` using `FIELD_LOC`. Register constants cover global/device registers, mailbox registers, EQ doorbells, ECC alarms, and v2 CMQ/interrupt registers.

Dependencies: Linux bitfield helpers and low-level MMIO primitives.

Integration role: low-level hardware ABI shim used by hardware-specific code to compose descriptor/context fields and access ROCEE registers.

Risks/study notes: macros assume correct field placement within 32-bit words and use `BUILD_BUG_ON` to reject invalid cross-word fields. This header is core to binary layout correctness.
