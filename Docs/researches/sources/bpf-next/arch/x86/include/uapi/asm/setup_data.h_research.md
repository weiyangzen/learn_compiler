# Research: sources/bpf-next/arch/x86/include/uapi/asm/setup_data.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/uapi/asm/setup_data.h`
Purpose: extensible boot setup-data UAPI defining tagged payload nodes, indirect payloads, boot E820 entries, Jailhouse handoff, IMA carryover, and kexec handover metadata. Important symbols: `SETUP_*` type IDs, `struct setup_data`, `struct setup_indirect`, `struct boot_e820_entry`, `struct jailhouse_setup_data`, `struct kho_data`. Dependencies/integration: paired with `bootparam.h` and bootloader/kernel handoff logic. Risks/study notes: setup type numbers are protocol ABI; indirect flagging and packed substructures matter for parsers.
