# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/wrong_frame_bt_full-main.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/wrong_frame_bt_full-main.c`
Main side of a two-file backtrace/full-frame test. It creates a VLA `my_table[my_table_size]` derived from global `dyn_arr_size`, fills it, then calls `opaque_routine()`. Integration role is to expose dynamic local arrays in one frame while another translation unit provides the callee; risk is frame-selection/debug-info sensitivity around VLAs.
