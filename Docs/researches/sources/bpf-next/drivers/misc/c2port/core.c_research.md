# Research: sources/bpf-next/drivers/misc/c2port/core.c

Source group: `group-002301-290d990e8ff3`
Grouped report: `Docs/researches/groups/group-002301-290d990e8ff3_research.md`

## `sources/bpf-next/drivers/misc/c2port/core.c`
- Purpose: generic Silicon Labs C2 core implementing the wire protocol, sysfs control surface, flash read/write/erase flows, and registration API for hardware backends.
- Key symbols: low-level protocol helpers `c2port_reset`, `c2port_write_ar/dr`, `c2port_read_ar/dr`, `c2port_poll_in_busy`, `c2port_poll_out_ready`; sysfs attributes like `access`, `reset`, `dev_id`, `flash_access`, `flash_erase`; binary attribute `flash_data`; exported `c2port_device_register/unregister`.
- Dependencies/integration: depends on backend `struct c2port_ops` callbacks from `linux/c2port.h`; creates a `c2port` class device and per-port sysfs/binfs interface; uses IDR for dynamic numbering.
- Risks: protocol timing relies on local IRQ disabling and microsecond delays. Many flash operations return `-EBUSY` for protocol status mismatches, so user-visible failure causes are coarse. `device_destroy(c2port_class, c2dev->id)` uses the ID directly as devt, matching `device_create(..., 0, ...)` style but worth noting.
- Study notes: the sysfs API is the actual programming interface. Flash reads/writes are chunked at 128 bytes and require both `access` and `flash_access` to be enabled first.
