# Research: sources/binutils-gdb/gdb/features/tic6x-core.xml

Source group: `group-000306-be6031ec3e8e`
Grouped report: `Docs/researches/groups/group-000306-be6031ec3e8e_research.md`

## `sources/binutils-gdb/gdb/features/tic6x-core.xml`
Base TI C6x core register fragment. It defines the A and B register banks plus `CSR` and `PC`, all 32-bit except `PC` being `code_ptr`. Its integration role is the shared foundation for all C6x Linux profiles shown here. Study note: the XML is more useful than the C helper for architecture study because it isolates the actual register set from numbering mechanics.
