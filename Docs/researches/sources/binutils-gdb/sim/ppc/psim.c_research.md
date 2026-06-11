# Research: sources/binutils-gdb/sim/ppc/psim.c

Source group: `group-000640-94977860359f`
Grouped report: `Docs/researches/groups/group-000640-94977860359f_research.md`

## `sources/binutils-gdb/sim/ppc/psim.c`
Core simulator implementation: builds the base device tree, parses CLI options, creates CPUs/memory/monitor/emulation objects, manages stop/restart via `setjmp`/`longjmp`, and exposes register/memory inspection helpers. Key symbols are `struct _psim`, the runtime config globals (`current_*`), `psim_create/init/run/step`, and the register/memory accessors; notable risks are the malformed `-m` option string (`"/openprom/options/model \"%s"`), `psim_write_memory` ignoring its `violate_read_only_section` argument and always passing `1`, and several fixed-buffer formatting/parsing paths.
