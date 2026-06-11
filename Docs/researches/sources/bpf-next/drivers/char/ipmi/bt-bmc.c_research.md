# Research: sources/bpf-next/drivers/char/ipmi/bt-bmc.c

Source group: `group-001084-3024d23d1645`
Grouped report: `Docs/researches/groups/group-001084-3024d23d1645_research.md`

## `sources/bpf-next/drivers/char/ipmi/bt-bmc.c`
BMC-side Aspeed BT interface exposed as a misc character device (`ipmi-bt-host`), letting userspace read host-to-BMC IPMI requests and write BMC-to-host responses over the BT register block. Core symbols are the BT register definitions, FIFO pointer helpers, single-open enforcement via `open_count`, and the IRQ-or-timer wakeup model used to drive `poll()` and blocking I/O. Risks/study notes: `open_count` is global across all instances, not per-device, and the file assumes BT framing semantics where the first byte is a length that excludes itself.
