# Research: sources/bpf-next/drivers/scsi/megaraid.c

Source group: `group-003230-c0143aa3a20e`
Grouped report: `Docs/researches/groups/group-003230-c0143aa3a20e_research.md`

## `sources/bpf-next/drivers/scsi/megaraid.c`
- Purpose: legacy LSI/AMI MegaRAID PCI SCSI driver, including PCI probe/remove, mailbox transport, SCB lifecycle, `/proc` reporting, and a character-device ioctl interface.
- Important symbols/config: module parameters `max_cmd_per_lun`, `max_sectors_per_io`, and `max_mbox_busy_wait`; mailbox/MMIO macros `RDINDOOR`/`WRINDOOR`; command flow centers on `mega_build_cmd()`, `issue_scb()`, `issue_scb_block()`, `mega_cmd_done()`, and SCB free/pending/completed lists; management/control paths include `megadev_ioctl()`, `mega_internal_command()`, and many firmware capability probes (`mega_query_adapter()`, `mega_support_ext_cdb()`, `mega_support_random_del()`).
- Dependencies: PCI, DMA, SCSI midlayer, procfs, character devices, and a large private type/macro surface from `megaraid.h`.
- Integration role: full-stack adapter driver that translates SCSI commands into firmware mailbox or passthrough commands, handles interrupts, and exposes out-of-band management via ioctls and `/proc`.
- Risks: many code paths truncate DMA addresses to `u32` unless special 64-bit command forms are used; there is extensive polling and busy-waiting around mailbox ownership; legacy ioctl compatibility (`mega_m_to_n()` / `mega_n_to_m()`) is complex and security-sensitive; logical-drive versus physical-drive routing depends on boot-drive remapping and controller capabilities, making address mapping easy to get wrong.
- Study notes: first map the SCB state machine (`FREE` -> pending -> issued -> completed/free), then read `mega_build_cmd()` carefully because it contains the core logical/physical routing rules, command synthesis, and SG setup policy.
