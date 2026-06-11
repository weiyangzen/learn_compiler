# Research: sources/bpf-next/drivers/mtd/nand/raw/mpc5121_nfc.c

Source group: `group-002340-cb101b02f60e`
Grouped report: `Docs/researches/groups/group-002340-cb101b02f60e_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/mpc5121_nfc.c`
- Purpose: older Freescale MPC5121 NAND driver built around the legacy NAND interface (`cmdfunc`, `read_buf`, `write_buf`, `select_chip`) rather than `exec_op`.
- Important symbols/configuration: the controller register map at `NFC_*`, legacy private state `mpc5121_nfc_prv`, helper primitives like `mpc5121_nfc_send_cmd()/send_addr()/send_read_page()`, and RCW-derived geometry setup in `mpc5121_nfc_read_hw_config()`.
- Dependencies: platform/OF resource lookup, IRQ wait queue synchronization, clock enablement, and NAND core legacy hooks. Geometry is not discovered from the controller registers directly; it is derived from the SoC reset configuration word.
- Integration role: probe reads hardware boot configuration, maps SRAM-like main/spare buffers, wires legacy callbacks, sets soft ECC as the default engine, scans NAND, then registers a single MTD device. Board-specific ADS5121 chip-select expansion is handled by optional CPLD access.
- Risks: the controller cannot do true subpage operations, so reads/writes are emulated as full-page transfers. The driver assumes reset-time NFC configuration matches the attached NAND, and unusual board wiring is only supported for the ADS5121 CPLD path.
- Study notes: `mpc5121_nfc_command()` is the key legacy dispatcher; it rewrites some commands (`READ1`, `READOOB`, `SEQIN`) into controller-supported sequences. `mpc5121_nfc_copy_spare()` is worth reading because spare bytes are spread across multiple spare buffer windows rather than one contiguous OOB area.
