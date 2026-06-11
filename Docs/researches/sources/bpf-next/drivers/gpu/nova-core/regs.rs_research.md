# Research: sources/bpf-next/drivers/gpu/nova-core/regs.rs

Source group: `group-001850-3d57c64145e0`
Grouped report: `Docs/researches/groups/group-001850-3d57c64145e0_research.md`

## `sources/bpf-next/drivers/gpu/nova-core/regs.rs`
Typed MMIO register descriptions for Nova GPU bring-up. The file defines register blocks for PMC/PBUS/PFB/PGSP/PGC6/PDISP/FUSE/PFALCON/PFALCON2/PRISCV and adds helper methods such as framebuffer size calculation, WPR bound decoding, VGA workspace extraction, falcon reset, and chipset derivation.

Dependencies are the kernel `register!` machinery, `Bar0`, falcon/gpu enums, and numeric cast helpers. Integration-wise this is the ABI layer the falcon/GSP boot code reads and writes; main risks are chip-specific register differences, fallible bitfield-to-enum conversions, and comments that some array sizes/offset assumptions are conservative because hardware docs are incomplete.
