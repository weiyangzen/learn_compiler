# Research: sources/binutils-gdb/sim/common/hw-handles.c

Source group: `group-000599-c707187f4bd1`
Grouped report: `Docs/researches/groups/group-000599-c707187f4bd1_research.md`

## `sources/binutils-gdb/sim/common/hw-handles.c`
- Purpose: maintains a mapping between external numeric handles and internal device/instance pointers, roughly matching Open Firmware `phandle`/`ihandle` concepts.
- Important symbols: `struct hw_handle_mapping`, `struct hw_handle_data`, lookup functions `hw_handle_ihandle2`/`phandle2` and reverse mappings `hw_handle_2ihandle`/`2phandle`, plus add/remove helpers.
- Dependencies/integration: the root device owns the handle database and children share `hw_root(hw)->handles_of_hw`; instance creation uses this for `ihandle` registration.
- Risks/study notes: mappings are allocated with plain `ZALLOC` and `delete_hw_handle_data` is empty, so lifetime is effectively process-long; external IDs monotonically increase and are not compacted after removal.
