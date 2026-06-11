# Research: sources/bpf-next/drivers/usb/c67x00/c67x00-ll-hpi.c

Source group: `group-003397-2040a6d3d30d`
Grouped report: `Docs/researches/groups/group-003397-2040a6d3d30d_research.md`

## `sources/bpf-next/drivers/usb/c67x00/c67x00-ll-hpi.c`
- Purpose: low-level HPI transport and mailbox/LCP protocol for talking to C67X00 hardware, including register access, memory access, controller reset, host-port init, and interrupt completion handling.
- Important symbols: HPI register constants, `hpi_read/write_*`, `c67x00_ll_hpi_status()`, `c67x00_comm_exec_int()`, `c67x00_ll_reset()`, `c67x00_ll_husb_*()`, `c67x00_ll_read_mem_le16()`, `c67x00_ll_write_mem_le16()`.
- Dependencies/integration: used by `c67x00-drv.c` and `c67x00-hcd.c`; synchronizes register access with a spinlock and LCP command execution with a mutex plus completion.
- Risks/study notes: code assumes HPI access is safe from IRQ context and enforces device timing with `ndelay(125ns)`; several command failures call `BUG_ON()` because callers have no recovery path; endianness handling is explicit and asymmetric (`addr` in CPU endian, data in little-endian), which is a key point when studying binary/protocol correctness.
