# Research: sources/bpf-next/drivers/media/pci/mantis/mantis_uart.h

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/mantis/mantis_uart.h`
- **Purpose/integration:** UART register offsets/bitfields plus enums for baud and parity used by `mantis_hwconfig`.
- **Risks/study notes:** `enum mantis_parity` order is `NONE, EVEN, ODD`, while the human-readable string table in `mantis_uart.c` is `NONE, ODD, EVEN`; that mismatch is worth verifying against actual register encoding.
