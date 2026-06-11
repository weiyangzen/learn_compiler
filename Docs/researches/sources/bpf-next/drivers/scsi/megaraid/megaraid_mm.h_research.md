# Research: sources/bpf-next/drivers/scsi/megaraid/megaraid_mm.h

Source group: `group-003231-21f78ff8cfb6`
Grouped report: `Docs/researches/groups/group-003231-21f78ff8cfb6_research.md`

## `sources/bpf-next/drivers/scsi/megaraid/megaraid_mm.h`
- Purpose: header for the common management module, mainly defining the deprecated legacy ioctl packet `mimd_t` and module version/debug constants.
- Important symbols/config: `LSI_COMMON_MOD_VERSION`, `LSI_DBGLVL`, `MRAID_MM_INIT_BUFF_SIZE`, and `mimd_t` with 32/64-bit conditional user-pointer layout plus embedded mailbox/passthru payload.
- Dependencies: core kernel headers, usercopy, miscdevice/module infrastructure, and mailbox/ioctl shared headers.
- Integration role: provides the userspace compatibility packet consumed by `megaraid_mm.c` for old MegaRAID applications, then translated into `uioc_t`.
- Risks: `mimd_t` is packed, pointer-size-conditional, and explicitly deprecated; any compat or alignment mistake directly affects ioctl ABI stability.
- Study notes: this file is small but important if tracing old application compatibility. `mimd_t` maps almost one-for-one to the legacy ioctl structures seen in the older top-level `megaraid.h`.
