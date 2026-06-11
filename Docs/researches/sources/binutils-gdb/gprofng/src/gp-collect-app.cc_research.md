# Research: sources/binutils-gdb/gprofng/src/gp-collect-app.cc

Source group: `group-000474-394e88fc69f8`
Grouped report: `Docs/researches/groups/group-000474-394e88fc69f8_research.md`

## `sources/binutils-gdb/gprofng/src/gp-collect-app.cc`
This is the main collector front-end for `gprofng collect app`. It installs signal handlers, parses a large option surface into `Coll_Ctrl`, sets up experiments, optional output redirection, warning logging, CPU-frequency metadata, labels, attach/debug modes, and finally either `execvp`s or `traceme`s the target; helper routines include `warn_*`, `check_args`, `do_flag`, `set_output`, and `traceme`. Integration is broad (`Coll_Ctrl`, hardware counter support, environment setup, experiment files); study risks are the very stateful global/static control flow and the large hand-written parser, which is hard to audit for option interaction bugs.
