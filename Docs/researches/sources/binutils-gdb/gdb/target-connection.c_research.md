# Research: sources/binutils-gdb/gdb/target-connection.c

Source group: `group-000364-5bc7f47b5537`
Grouped report: `Docs/researches/groups/group-000364-5bc7f47b5537_research.md`

## `sources/binutils-gdb/gdb/target-connection.c`
- Purpose: maintains GDB’s global list of active target connections and implements `info connections`.
- Important symbols/configuration: static `std::map<int, process_stratum_target *> process_targets`, monotonic `highest_target_connection_num`, `connection_list_add/remove`, `make_target_connection_string`, `print_connection`, and `info_connections_command`; removal notifies `gdb::observers::connection_removed` before clearing the target’s `connection_number`.
- Dependencies/integration/risks/study notes: integrates with `process_stratum_target`, `inferior`, `ui_out`, observer infrastructure, and command registration; raw pointers in a global map mean lifetime discipline matters, and numbering is never reused.
