# Research: sources/bpf-next/drivers/comedi/drivers/tests/ni_routes_test.c

Source group: `group-001213-6160f8c4c799`
Grouped report: `Docs/researches/groups/group-001213-6160f8c4c799_research.md`

## `sources/bpf-next/drivers/comedi/drivers/tests/ni_routes_test.c`
Kernel module test file for `ni_routes.c`; it builds fake NI board/routing data and validates route assignment, sorting, lookup, register mapping, trigger-arg helpers, and classification helpers such as `ni_is_cmd_dest()`, `channel_is_pfi()`, and `channel_is_rtsi()`. Important local scaffolding is `DR` (`struct ni_device_routes`), `RV` (route-value matrix), and macros like `O/B/V/RVI` used to translate between symbolic NI names and table offsets; it depends on `ni_stc.h`, `ni_routes.h`, and the tiny `unittest.h` framework. Integration-wise it is a self-registering test module (`module_init`) that exercises both real board-selection paths (`ni_assign_device_routes` for E/M series) and fake-table behavior. Main risks/study notes: the tests assume route tables are pre-sorted or sort them once, indirect-routing semantics are only covered through handcrafted mux examples, and some assertions intentionally validate behavior that ignores device-route validity when only register tables are consulted.
