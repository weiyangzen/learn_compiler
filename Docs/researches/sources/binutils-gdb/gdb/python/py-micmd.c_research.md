# Research: sources/binutils-gdb/gdb/python/py-micmd.c

Source group: `group-000342-c848eacd53b2`
Grouped report: `Docs/researches/groups/group-000342-c848eacd53b2_research.md`

## `sources/binutils-gdb/gdb/python/py-micmd.c`
- Purpose: implements Python-defined MI commands via `gdb.MICommand`, including installation into and removal from the MI command table.
- Important symbols: `micmdpy_object` stores the installed `mi_command_py*` backlink and owned command-name string; `mi_command_py` subclasses `mi_command` and dispatches to Python `invoke`; `micmdpy_install_command` installs or hot-swaps Python commands; `micmdpy_uninstall_command` removes them; `micmdpy_init` validates names and registers commands; `installed` property toggles runtime availability.
- Dependencies: MI command table APIs (`mi_cmd_lookup`, `insert_mi_cmd_entry`, `remove_mi_cmd_entry`), Python call helpers, MI result serialization from `py-mi.c`, charset helpers, and debug command registration.
- Integration role: lets Python extend the MI command set, including replacing earlier Python MI commands under the same name while forbidding replacement of native MI commands.
- Risks: lifecycle/ownership is subtle because the C++ command object holds a Python ref while the Python object owns the command-name storage; reinitialization with a different name is forbidden to avoid invalid self-deletion scenarios; results from `invoke` must be dict-or-`None`.
- Study notes: `swap_python_object` is the most delicate code here; it preserves the installed MI command while replacing the Python implementation object.
