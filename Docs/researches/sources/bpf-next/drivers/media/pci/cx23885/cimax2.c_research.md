# Research: sources/bpf-next/drivers/media/pci/cx23885/cimax2.c

Source group: `group-002159-5a9141f4f708`
Grouped report: `Docs/researches/groups/group-002159-5a9141f4f708_research.md`

## `sources/bpf-next/drivers/media/pci/cx23885/cimax2.c`
- Purpose: implements CI support for NetUP Dual DVB-S2 CI cards using a CIMax2 device accessed through I2C plus cx23885 GPIO/MC417 bus cycles.
- Important symbols: `struct netup_ci_state` stores CA state, I2C adapter/address, IRQ mode, and workqueue; `netup_read_i2c()`/`netup_write_i2c()` wrap small register transfers; `netup_ci_op_cam()` performs CAM memory/control reads and writes by programming CIMax mode over I2C and then toggling MC417 GPIO lines; `netup_read_ci_status()` handles FR/DA IRQ plus slower presence polling; public lifecycle and IRQ entry points are `netup_ci_init()`, `netup_ci_exit()`, and `netup_ci_slot_status()`.
- Dependencies: `dvb_ca_en50221`, I2C core, cx23885 register helpers/macros, workqueues, and board port structures.
- Integration role: board-specific CAM implementation for a different CI hardware path than `altera-ci.c`. It plugs directly into cx23885 TS ports and DVB CA APIs.
- Risks: mixed I2C-plus-GPIO protocol is timing-sensitive; `netup_ci_get_mem()` busy-waits on ACK for only 1 ms; `netup_ci_op_cam()` caches `current_ci_flag`, so stale mode state would break accesses if external actors reprogram the chip; status work mixes fast IRQ servicing and deferred presence detection.
- Study notes: compare this with `altera-ci.c`: both expose `dvb_ca_en50221`, but this one is card-specific and not split into a standalone module.
