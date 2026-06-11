# Research: sources/bpf-next/include/uapi/misc/mrvl_cn10k_dpi.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/misc/mrvl_cn10k_dpi.h`
Purpose: ioctl ABI for Marvell CN10K DPI engine configuration. Important symbols are `DPI_MAX_ENGINES`, config structs for MPS/MRRS and engine FIFO/MOLR, and ioctl numbers `DPI_MPS_MRRS_CFG`/`DPI_ENGINE_CFG`. Depends on `linux/types.h`; integration role is low-level device tuning from userspace. Risk/study note: small, fixed-layout config structs imply strict ioctl payload sizing.
