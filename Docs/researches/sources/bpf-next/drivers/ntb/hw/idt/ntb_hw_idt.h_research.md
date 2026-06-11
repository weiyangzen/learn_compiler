# Research: sources/bpf-next/drivers/ntb/hw/idt/ntb_hw_idt.h

Source group: `group-002928-d56f44fbeb7c`
Grouped report: `Docs/researches/groups/group-002928-d56f44fbeb7c_research.md`

## `sources/bpf-next/drivers/ntb/hw/idt/ntb_hw_idt.h`
Defines the IDT NTB hardware ABI for the driver: PCI IDs, register offsets, bitfield constants, helper macros, topology/resource limits, and all private driver data structures.

- `IDT_PCI_DEVICE_IDS` builds `struct pci_device_id` entries with class filtering and embeds per-model configuration through `driver_data`.
- The header is register-heavy: NT local config-space offsets (`IDT_NT_*`) and switch-global offsets (`IDT_SW_*`) cover ports, partitions, messages, doorbells, switch events, BAR setup, LUT, mapping table, and temperature sensor blocks.
- Bitfield helpers `GET_FIELD`, `SET_FIELD`, and `IS_FLD_SET` are central to the implementation; most of the `.c` file manipulates registers through these macros.
- Resource/configuration constants matter to semantics: `IDT_MSG_CNT=4`, `IDT_BAR_CNT=6`, `IDT_MAX_NR_MWS=29`, `IDT_TRANS_ALIGN=4`, `IDT_DIR_SIZE_ALIGN=1`, and temperature bounds/format expectations.
- Private structures encode the driver model: `idt_mw_cfg` describes inferred memory-window capabilities; `idt_ntb_peer` stores discovered remote ports; `idt_ntb_dev` aggregates NTB core state, peer maps, locks, MMIO base, hwmon mutex, and DebugFS node.
- Table descriptor structs `idt_ntb_bar`, `idt_ntb_msg`, `idt_ntb_regs`, `idt_ntb_port`, and `idt_ntb_part` are the data-model backing for the static tables in `ntb_hw_idt.c`.
- Dependencies/integration: pulls in Linux PCI/NTB/interrupt/spinlock/mutex types and exposes `to_ndev_ntb` for NTB core callback implementations.
- Risks: `struct idt_89hpes_cfg` uses a flexible array member and driver_data pointer casting, so correctness depends on all static instances being laid out exactly as expected. `port_idx_map`/`part_idx_map` are `char`, so sentinel use with `-EINVAL` relies on truncation conventions.
- Study notes: this header is the authoritative hardware map; understanding the driver mostly means understanding how these offsets and masks are grouped.
