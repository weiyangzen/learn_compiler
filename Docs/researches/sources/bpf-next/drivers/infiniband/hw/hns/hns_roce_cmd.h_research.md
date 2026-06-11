# Research: sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_cmd.h

Source group: `group-001987-379539306561`
Grouped report: `Docs/researches/groups/group-001987-379539306561_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_cmd.h`
Purpose: command opcode definitions and mailbox helper prototypes.

Important symbols/configuration: `HNS_ROCE_MAILBOX_SIZE` is 4096, timeout is 10 seconds. Enums define firmware opcodes for BT programming, context create/destroy/query, EQs, QP transitions, SRQ operations, and timer tables.

Dependencies: types such as `struct hns_roce_dev` and `struct hns_roce_cmd_mailbox` come from `hns_roce_device.h`.

Integration role: command ID registry shared between resource code and hardware command transport.

Risks/study notes: opcode layout is hardware ABI; any mismatch with firmware would be catastrophic. The header separates older BT/query opcodes from create/destroy/transition opcodes.
