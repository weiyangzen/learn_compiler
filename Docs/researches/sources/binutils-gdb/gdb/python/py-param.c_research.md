# Research: sources/binutils-gdb/gdb/python/py-param.c

Source group: `group-000342-c848eacd53b2`
Grouped report: `Docs/researches/groups/group-000342-c848eacd53b2_research.md`

## `sources/binutils-gdb/gdb/python/py-param.c`
- Purpose: implements Python-defined GDB `set/show` parameters as `gdb.Parameter`, with support for many native parameter types.
- Important symbols: `py_param_types` and `param_to_var[]` map Python constants to GDB `var_types`; `parmpy_object` stores the active value plus enum metadata; `make_setting` wraps stored state into the generic `setting` abstraction; `set_parameter_value` validates and assigns Python `value`; `parmpy_init` parses constructor args, computes enum values, derives doc strings, and registers paired set/show commands via `add_setshow_generic`.
- Dependencies: CLI set/show command registration APIs, parameter/setting abstractions, Python string/int/bool handling, color support from `py-color.h`, and command-name parsing/docstring helpers.
- Integration role: lets Python add first-class debugger parameters that behave like native GDB settings, including help text and `show` behavior.
- Risks: ownership is tricky for enum string tables and heap-allocated `std::string`; range/literal validation for integer-like settings is nuanced (`unlimited`, `None`, zero/nonzero variants); `parmpy_dealloc` only destroys stored C++ state and does not obviously call `tp_free`, so object finalization deserves scrutiny.
- Study notes: `param_to_var[]` and `set_parameter_value` are the key tables/functions for understanding semantics; this file is one of the more type-system-heavy Python bridge pieces.
