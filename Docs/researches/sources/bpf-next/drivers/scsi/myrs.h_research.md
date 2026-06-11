# Research: sources/bpf-next/drivers/scsi/myrs.h

Source group: `group-003247-23b8490f2a7e`
Grouped report: `Docs/researches/groups/group-003247-23b8490f2a7e_research.md`

## `sources/bpf-next/drivers/scsi/myrs.h`
Purpose: firmware ABI/header for the newer DAC960 V2 SCSI-interface driver. It defines opcodes, IOCTLs, controller/device info payloads, event/health buffers, command/status mailbox layouts, the HBA runtime state, and MMIO register maps for GEM/BA/LP families.

Important symbols/configuration: `enum myrs_cmd_opcode` and `enum myrs_ioctl_opcode` define the controller command surface; `struct myrs_ctlr_info`, `myrs_ldev_info`, `myrs_pdev_info`, `myrs_fwstat`, and `myrs_event` are the major DMA reply formats; `struct myrs_cmd_ctrl`, `myrs_cmd_tmo`, `myrs_pdev`, `myrs_ldev`, `union myrs_sgl`, and especially `union myrs_cmd_mbox` define the 64-byte command mailbox ABI used by `myrs.c`; `struct myrs_cmdblk` is the in-kernel submission/completion wrapper; `struct myrs_hba` stores mailbox rings, DMA pools, monitor state, controller info/event buffers, and hardware hooks.

Dependencies/integration role: this header is the shared protocol contract between `myrs.c`, Linux kernel subsystems, and controller firmware. It bridges SCSI requests into mailbox formats and hardware interrupts back into Linux completions/results.

Risks: like `myrb.h`, this file uses packed structs and bitfields extensively, so binary layout correctness is critical; register constants and mailbox field sizes are hardware-facing and must not drift; `MYRS_IOCTL_UNPAUS_EDEVICE` looks like a typo in the enum name, which is harmless if used consistently but is easy to misuse in later code.

Study notes: start with `union myrs_cmd_mbox`, because nearly all driver behavior is field-filling into one of its variants. Then map those mailbox fields to `struct myrs_hba` ring pointers and the GEM/BA/LP register definitions at the bottom of the file.
