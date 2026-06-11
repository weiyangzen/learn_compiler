# Research: sources/bpf-next/include/uapi/linux/genwqe/genwqe_card.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/genwqe/genwqe_card.h`
Purpose: Large ioctl/MMIO UAPI for IBM GenWQE accelerator cards, covering register access, DMA command submission, memory pinning, and flash/bitstream operations.
Important symbols: Extensive register-offset macros (`IO_SLU_*`, `IO_HSU_*`, `IO_APP_*`), command/result constants (`DDCB_*`, `SLCMD_*`), DMA translation helpers `ATS_SET_FLAGS`/`ATS_GET_FLAGS`, and ABI structs such as `genwqe_reg_io`, `genwqe_ddcb_cmd`, `genwqe_mem`, `genwqe_bitstream`, `genwqe_debug_data`.
Dependencies/integration: Depends on `<linux/types.h>` and `<linux/ioctl.h>`; designed for userspace tools talking to `/dev/genwqe` and coordinating with driver-managed DMA mappings and hardware queueing.
Risks/study notes: This is strongly ABI- and layout-sensitive; unions, timestamps, and ATS nibble encoding must match hardware expectations exactly. `GENWQE_EXECUTE_DDCB` explicitly documents kernel-side copy-in/copy-out behavior, which matters for security review and userspace marshaling.
