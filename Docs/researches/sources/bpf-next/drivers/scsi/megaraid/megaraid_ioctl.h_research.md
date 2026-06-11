# Research: sources/bpf-next/drivers/scsi/megaraid/megaraid_ioctl.h

Source group: `group-003231-21f78ff8cfb6`
Grouped report: `Docs/researches/groups/group-003231-21f78ff8cfb6_research.md`

## `sources/bpf-next/drivers/scsi/megaraid/megaraid_ioctl.h`
- Purpose: shared ioctl/management ABI header between user space, the common management module, and low-level MegaRAID drivers.
- Important symbols/config: logging levels and `con_log`, ioctl command namespace (`MEGAIOC_MAGIC`, `MEGAIOCCMD`, `USCSICMD`, `GET_*` opcodes), packet formats `uioc_t`, `mraid_hba_info_t`, `mcontroller_t`, DMA-pool descriptor `mm_dmapool_t`, and registration object `mraid_mmadp_t`.
- Dependencies: kernel types, timers/semaphores, list handling, DMA pool support, and mailbox protocol types from `mbox_defs.h`.
- Integration role: `uioc_t` is the normalized kernel-internal management packet understood by low-level drivers; `mraid_mmadp_t` is the registration contract used by `megaraid_mm.c` to expose a char-device ioctl path to specific adapters.
- Risks: `uioc_t` is dual-purpose, mixing user ABI fields and driver-private state in one packed/aligned object; callbacks and DMA buffers are embedded into the same struct, so lifecycle discipline matters; old/new ioctl formats coexist, increasing compatibility complexity.
- Study notes: focus on `uioc_t` and `mraid_mmadp_t`. They explain nearly all interactions between `megaraid_mm.c` and `megaraid_mbox.c`.
