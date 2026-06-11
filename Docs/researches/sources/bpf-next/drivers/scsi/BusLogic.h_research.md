# Research: sources/bpf-next/drivers/scsi/BusLogic.h

Source group: `group-003167-6bb837a88d77`
Grouped report: `Docs/researches/groups/group-003167-6bb837a88d77_research.md`

## `sources/bpf-next/drivers/scsi/BusLogic.h`

- Purpose: shared definition header for the BusLogic driver. It captures firmware register layout, command opcodes, mailbox/CCB wire formats, driver configuration structures, adapter runtime state, logging helpers, and inline hardware accessors.
- Important symbols/configuration:
  - Driver-wide limits: `BLOGIC_MAX_ADAPTERS` 16, `BLOGIC_MAXDEV` 16, `BLOGIC_SG_LIMIT` 128, `BLOGIC_MAX_TAG_DEPTH` 64, `BLOGIC_MAX_MAILBOX` 211, `BLOGIC_CCB_GRP_ALLOCSIZE` 7.
  - Logging infrastructure uses `blogic_msglevelmap[]` and macros `blogic_announce/info/notice/warn/err`.
  - Adapter typing and bus typing are encoded by `enum blogic_adapter_type`, `enum blogic_adapter_bus_type`, helper arrays like `blogic_adapter_addr_count[]` and `blogic_adater_bus_types[]`.
  - Firmware-facing unions/structs define raw interface ABI:
    - I/O registers: `blogic_cntrl_reg`, `blogic_stat_reg`, `blogic_int_reg`, `blogic_geo_reg`.
    - Command/response formats: `blogic_board_id`, `blogic_config`, `blogic_setup_info`, `blogic_ext_setup`, `blogic_adapter_info`, `blogic_autoscsi`, `blogic_fetch_localram`.
    - Mailboxes and CCBs: `blogic_outbox`, `blogic_inbox`, `blogic_ccb`, `blogic_sg_seg`.
  - `struct blogic_adapter` is the central runtime state object: bus addresses, capabilities, queue depths, option state, CCB/mailbox lists, per-target flags/stats, reset timestamps, message buffer, and FlashPoint handle/info.
  - Inline port I/O helpers `blogic_busreset()`, `blogic_intreset()`, `blogic_softreset()`, `blogic_hardreset()`, `blogic_rdstatus()`, `blogic_execmbox()` abstract the legacy hardware interface.
  - Utility helpers `virt_to_32bit_virt()`, `blogic_inc_count()`, `blogic_addcount()`, `blogic_incszbucket()` support statistics and 32-bit firmware ABI adaptation.
- Dependencies:
  - Uses PCI, SCSI, Linux kernel types, port I/O (`inb/outb`), and conditionally FlashPoint-specific fields under `CONFIG_SCSI_FLASHPOINT`.
  - Function prototypes at the end couple tightly to `BusLogic.c`.
- Integration role: this header defines both the hardware protocol and the driver’s in-memory model. `BusLogic.c` consumes it almost everywhere, and `FlashPoint.c` interoperability depends on the shared `blogic_ccb` / `fpoint_info` layout.
- Risks:
  - Many packed/bitfield structs model firmware bytes directly; layout correctness is critical and architecture-sensitive.
  - Several global arrays (`blogic_msglevelmap`, `blogic_adapter_busnames`, `blogic_adater_bus_types`) are writable `static char *`/`static ...[]` legacy definitions.
  - `blogic_ccb` blends firmware-defined bytes, FlashPoint-private payload, and Linux driver state in one struct; any size/layout drift is dangerous.
  - `virt_to_32bit_virt()` and multiple `u32` address fields reinforce the 32-bit address contract; misuse on unsupported DMA topologies would fail.
- Study notes:
  - `struct blogic_ccb` and `struct blogic_adapter` are the two most important types for understanding runtime flow.
  - The opcodes and reply structs explain nearly all `blogic_cmd()` traffic in the C file.
  - The compile-time `CONFIG_SCSI_FLASHPOINT` split materially changes semantics; keep both branches in mind while reading the implementation.
