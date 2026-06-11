# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3vf/hclgevf_main.h

Source group: `group-002468-6934cd746404`
Grouped report: `Docs/researches/groups/group-002468-6934cd746404_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3vf/hclgevf_main.h`
- Primary VF driver header defining register offsets, reset bits, queue/vector constants, device state bits, and the central runtime object `struct hclgevf_dev`.
- Key configuration/data symbols are `HCLGEVF_*` register macros, `enum hclgevf_states`, `struct hclgevf_mac`, `struct hclgevf_rst_stats`, MAC-table tracking structs, and `struct hclgevf_dev` fields for reset/mailbox state, MSI vectors, queue geometry, RSS, VLAN retry bitmap, client handles, and devlink.
- It depends on mailbox/common command/RSS/stat headers and `hnae3`; the header is the ABI boundary among `main`, `mbx`, `regs`, and client-facing callbacks.
- Risks are mostly structural: many fields are cross-thread/shared-state primitives without encapsulation, so invariants live in `.c` code; incorrect use of state bits, vector arrays, or reset/mailbox fields would break service-task logic.
- Study note: map this struct against the lifecycle in `hclgevf_main.c`; most confusing behavior becomes clearer once each field is tied to init, reset, IRQ, or periodic service paths.
