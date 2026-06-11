# Research: sources/bpf-next/drivers/net/wireless/st/cw1200/hwio.c

Source group: `group-002912-9586cfbea51f`
Grouped report: `Docs/researches/groups/group-002912-9586cfbea51f_research.md`

## `sources/bpf-next/drivers/net/wireless/st/cw1200/hwio.c`
- Implements low-level register and queue-mode data access on top of `hwbus_ops`, including address translation and retry logic.
- The core helpers are `cw1200_reg_read/write()`, `cw1200_data_read/write()`, `cw1200_indirect_read()`, `cw1200_apb_write()`, and `__cw1200_irq_enable()`. Internal helpers convert values to/from little-endian 16/32-bit register formats.
- `cw1200_data_read()`/`cw1200_data_write()` handle queue buffer IDs and limited retries, while `cw1200_indirect_read()` drives AHB/APB prefetch-style indirect access through shared register windows.
- Depends on register constants from `hwio.h`, transport hooks from `hwbus.h`, and shared state in `cw1200_common`.
- Integration role: this is the transport-neutral register/data I/O layer used by firmware load, BH RX/TX, and interrupt enable logic.
- Risks/study notes: alignment is enforced for larger buffers. Retry logic logs but does not escalate beyond returning the last error. Queue buffer IDs wrap differently for RX (`& 3`) and TX (`& 31`), matching device queue semantics.
