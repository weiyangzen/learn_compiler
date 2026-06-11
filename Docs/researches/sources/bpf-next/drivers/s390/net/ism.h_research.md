# Research: sources/bpf-next/drivers/s390/net/ism.h

Source group: `group-003161-8ed149032bf6`
Grouped report: `Docs/researches/groups/group-003161-8ed149032bf6_research.md`

## `sources/bpf-next/drivers/s390/net/ism.h`
- Purpose: hardware/protocol header for the s390 ISM PCI driver, defining command formats, event queue layout, device runtime state, and low-level I/O helpers.
- Important symbols: command IDs such as `ISM_REG_SBA`, `ISM_REG_IEQ`, `ISM_REG_DMB`, `ISM_SIGNAL_IEQ`; request/response unions `ism_reg_sba`, `ism_reg_ieq`, `ism_read_gid`, `ism_qi`, `ism_query_rgid`, `ism_reg_dmb`, `ism_sig_ieq`, `ism_unreg_dmb`; runtime structs `ism_eq`, `ism_sba`, and `ism_dev`.
- ABI/binary-tooling notes: most command unions are explicitly `__aligned(...)`; event queue and summary-bit-array layouts are hardware-facing and fixed-size; `ISM_CREATE_REQ` and low-level helpers `__ism_read_cmd()`, `__ism_write_cmd()`, and `__ism_move()` build zPCI requests directly.
- Dependencies: s390 PCI/zPCI headers, DIBS APIs, DMA concepts, and kernel bitmaps/spinlocks.
- Integration role: provides the hardware contract consumed by `ism_drv.c`; nothing here is CTCM-specific.
- Risks: layout changes would break device command ABI; the DMB bitmap intentionally skips the first word for alignment, so callers must respect `ISM_DMB_WORD_OFFSET`/`ISM_DMB_BIT_OFFSET`; low-level helpers advance raw pointers and lengths in 8-byte units.
- Study notes: this file is the right place to understand what the driver sends to firmware/device before reading the operational code in `ism_drv.c`.
