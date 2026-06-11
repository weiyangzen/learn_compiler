# Research: sources/bpf-next/scripts/gdb/linux/constants.py.in

Source group: `group-004186-df6fb62fa1b0`
Grouped report: `Docs/researches/groups/group-004186-df6fb62fa1b0_research.md`

## `sources/bpf-next/scripts/gdb/linux/constants.py.in`
Template source for generated `linux/constants.py`. It uses C preprocessing to pull numeric constants and `IS_BUILTIN()` results from kernel headers/config into Python bindings like `LX_SB_RDONLY`, `LX_CONFIG_BPF`, and `LX_MAPLE_NODE_MASK`. This file is central integration glue: nearly every Python helper branches on these generated values. Risks are build-coupling and parseability; only constants expressible through the simple `LX_VALUE`/`LX_GDBPARSED`/`LX_CONFIG` macros survive into Python.
