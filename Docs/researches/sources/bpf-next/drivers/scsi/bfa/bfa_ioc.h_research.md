# Research: sources/bpf-next/drivers/scsi/bfa/bfa_ioc.h

Source group: `group-003186-870ca0b3262b`
Grouped report: `Docs/researches/groups/group-003186-870ca0b3262b_research.md`

## `sources/bpf-next/drivers/scsi/bfa/bfa_ioc.h`
- Purpose: central IOC/adapter header for the BFA driver. It defines timer, DMA/KVA memory bookkeeping, mailbox plumbing, IOC/IOCPF state-machine types, hardware-interface vtable, and per-feature module state for SFP, flash, diag, PHY, FRU, ASIC-block config, and driver config.
- Important symbols/configuration: `struct bfa_ioc_s` is the core runtime object; `struct bfa_ioc_hwif_s` abstracts ASIC-generation-specific behavior; `enum ioc_event` and `enum iocpf_event` drive IOC state machines; `struct bfa_ioc_regs_s` names mapped MMIO registers; `BFA_TIMER_FREQ`, `BFA_DMA_ALIGN_SZ`, `BFI_SMEM_*`, `BFA_IOC_FW_SMEM_SIZE()`, and flash chunk macros are low-level configuration points.
- Dependencies: pulls in `bfad_drv.h`, `bfa_cs.h`, and `bfi.h`; relies on Linux kernel types/APIs like `list_head`, `readl/writel`, endianness helpers, `__iomem`, and firmware message/layout types from `bfi*`.
- Integration role: this header is the contract between common IOC logic, ASIC-specific implementations (`bfa_ioc_cb.c`, `bfa_ioc_ct.c`), higher-level modules (`bfa_port`, flash/SFP/diag/etc.), and embedded firmware image accessors (`bfi_image_*` externs).
- ABI/binary-tooling relevance: `#pragma pack(1)` around `struct bfa_dconf_*` makes that layout storage/flash-facing; `bfa_dma_be_addr_set()` and `__bfa_alen_set()` encode DMA addresses into firmware-visible big-endian structures; the firmware image globals and chunk getters expose built-in binary images.
- Risks: heavy cross-module coupling in one header; many async modules use ad hoc `busy`/`lock`/callback fields that are easy to desynchronize on IOC failure; endian-sensitive SG/DMA helpers are correctness-critical; state-machine/event enums are shared protocol surface.
- Study notes: track `notify_q` registration, `ioc_hwif` dispatch, and `*_meminfo`/`*_memclaim` patterns first; most higher modules follow the same mailbox + DMA-buffer + IOC-notify template declared here.
