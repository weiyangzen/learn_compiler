# Research: sources/binutils-gdb/gprofng/src/count.cc

Source group: `group-000473-dd5cb609e14a`
Grouped report: `Docs/researches/groups/group-000473-dd5cb609e14a_research.md`

## `sources/binutils-gdb/gprofng/src/count.cc`
`collect::get_count_data()` rewrites the current `collect` invocation into an exec of the external `bit` tool for count/static-count experiments. Important logic includes locating `bit` relative to `run_dir`, translating `Coll_Ctrl::get_count()` into `bit` flags (`-i static -M` vs `-M -u`), selectively forwarding/skipping original `collect` options up to `targ_index`, and optionally printing the reconstructed command with `StringBuilder`. Dependencies are `collect.h`, `collctrl.h`, `libiberty`, and utility output/i18n helpers; integration-wise this is the handoff point from gprofng CLI semantics to the compiler/instrumentation backend. Risks include hardcoded path rewriting (`/bin` to `/lib/compilers/bit` or `/prod/bin/bit`), fixed `command[8192]`, fragile option-copy switch logic, and `execvp()` replacing the current process after mutating output streams.
