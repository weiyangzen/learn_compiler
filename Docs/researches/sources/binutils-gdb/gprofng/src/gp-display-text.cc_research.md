# Research: sources/binutils-gdb/gprofng/src/gp-display-text.cc

Source group: `group-000474-394e88fc69f8`
Grouped report: `Docs/researches/groups/group-000474-394e88fc69f8_research.md`

## `sources/binutils-gdb/gprofng/src/gp-display-text.cc`
Implements the large text UI / scriptable report engine for `gprofng display text`. Key roles are tty enhancement re-exec (`reexec_enhance`), experiment loading and command prescan in `check_args`, interactive/script processing in `run`/`proc_script`, and a very wide `proc_cmd` dispatcher that drives views, filters, metrics, object selection, call trees, heap/I/O reports, dump/debug commands, and output redirection. Integration is across nearly the full gprofng analysis stack (`DbeSession`, `DbeView`, metrics, filters, path tree, printers); visible risks include at least two concrete defects: `seg_list()` allocates 3 columns but frees 4, and `filter_list()` builds 4 columns but calls `disp_list()` with `3`, so its “Status” column is effectively dropped.
