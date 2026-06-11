# Research: sources/bpf-next/drivers/scsi/megaraid/megaraid_mm.c

Source group: `group-003231-21f78ff8cfb6`
Grouped report: `Docs/researches/groups/group-003231-21f78ff8cfb6_research.md`

## `sources/bpf-next/drivers/scsi/megaraid/megaraid_mm.c`
- Purpose: common management module exposing a misc char device (`megadev0`) and translating user ioctls into normalized management packets for registered low-level MegaRAID drivers.
- Important symbols/config: global mutex `mraid_mm_mutex`, miscdevice `megaraid_mm_dev`, adapter registry (`adapters_list_g`, `adapters_count_g`), old-to-new ioctl conversion (`mimd_to_kioc`, `kioc_to_mimd`), DMA-buffer attachment, kioc pool management, timeout handling (`lld_timedout`), exported registration APIs `mraid_mm_register_adp`, `mraid_mm_unregister_adp`, `mraid_mm_adapter_app_handle`.
- Dependencies: `megaraid_mm.h` and thus `megaraid_ioctl.h`/`mbox_defs.h`, miscdevice layer, DMA pools, wait queues/timers, usercopy, and low-level-driver callback `issue_uioc`.
- Integration role: decouples user ABI handling from transport drivers. Registered LLDs supply an adapter descriptor and a callback; this module owns ioctl serialization, per-adapter kioc/mailbox/passthru pools, legacy MIMD compatibility, and timeout/offline policy.
- Risks: only legacy ioctl packets are accepted even though `uioc_t` support scaffolding exists; adapter lookup is positional in a global list, so application handles depend on registration order; timeout logic sets `adp->quiescent = 0` to offline the controller, which is semantically inverted from the name and easy to misuse; old ioctl conversion forbids ext passthru from userspace, limiting capability.
- Study notes: understand this file as a broker. The key flow is `mraid_mm_ioctl` -> `mimd_to_kioc` -> `lld_ioctl` -> LLD callback -> `ioctl_done` -> `kioc_to_mimd`.
