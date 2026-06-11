# Research: sources/binutils-gdb/gas/testsuite/gas/mips/compact-eh-1.s

Source group: `group-000258-ed1e3b075ab1`
Grouped report: `Docs/researches/groups/group-000258-ed1e3b075ab1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/compact-eh-1.s`
Compact EH entry test using `.cfi_sections .eh_frame_entry`, `.cfi_personality_id`, and `.cfi_fde_data 0x4,0x40`. It verifies that GAS can emit MIPS compact unwind metadata without LSDA.
