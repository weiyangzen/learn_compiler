# Research: sources/bpf-next/arch/m68k/include/asm/mac_iop.h

Source group: `group-000760-5e17a3562d65`
Grouped report: `Docs/researches/groups/group-000760-5e17a3562d65_research.md`

## `sources/bpf-next/arch/m68k/include/asm/mac_iop.h`
Purpose: register map, protocol constants, and kernel message structure for Macintosh I/O Processors (SCC and ISM). Important symbols are IOP base addresses, status bits (`IOP_*`), message/channel state constants, `struct mac_iop`, `struct iop_msg`, and APIs like `iop_send_message()`, `iop_upload_code()`, and `iop_register_interrupts()`. Integration role is the contract between the kernel and auxiliary microcontrollers used on some Macs. Risks/study notes: the shared-RAM/message protocol is stateful and firmware-like; struct/register layout accuracy is critical.
