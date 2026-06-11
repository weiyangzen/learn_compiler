# Research: sources/binutils-gdb/gprofng/src/collctrl.h

Source group: `group-000473-dd5cb609e14a`
Grouped report: `Docs/researches/groups/group-000473-dd5cb609e14a_research.md`

## `sources/binutils-gdb/gprofng/src/collctrl.h`
`Coll_Ctrl` is the central experiment-configuration object shared by `collect` and dbx-facing code; the header explicitly warns that API/enum changes must preserve compatibility across both builds. Important state covers experiment lifecycle (`opened`, `enabled`, `uinterrupt`), profiling modes (clock, sync, heap, I/O, HW counters, count data, Java, follow/fork, signals, size/time limits), naming/path fields (`uexpt_name`, `store_dir`, `store_ptr`), and HW counter storage via `Hwcentry hwctr[MAX_PICS]`. Dependencies are `hwcentry.h` and `cc_libcollector.h`, and the interface clearly feeds launch-time environment construction and experiment metadata generation (`build_data_desc`, `get_collect_args`, `update_expt_name`). Main risks are header-level ABI drift, many raw `char *` ownership boundaries, duplicated responsibilities across UI/CLI/debugger entrypoints, and tight coupling between clock timer changes and HW counter timing via `set_clkprof_timer_target`/`adjust_clkprof_timer`.
