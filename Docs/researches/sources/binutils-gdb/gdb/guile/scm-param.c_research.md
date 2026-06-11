# Research: sources/binutils-gdb/gdb/guile/scm-param.c

Source group: `group-000314-97efac4c7947`
Grouped report: `Docs/researches/groups/group-000314-97efac4c7947_research.md`

## `sources/binutils-gdb/gdb/guile/scm-param.c`
- Purpose: implements Scheme-defined `set/show` parameters as `<gdb:parameter>` smobs, mapping Guile-facing parameter types onto native GDB `var_types`.
- Important symbols: `param_smob`, `pascm_variable` union, `scm_param_types` plus `param_to_var[]`, `make_setting`, `compute_enum_list`, `add_setshow_generic`, `make-parameter`, `register-parameter!`, `parameter-value`, and `set-parameter-value!`.
- Dependencies/integration: deeply tied to GDB CLI parameter machinery (`add_setshow_*` families, `setting`, `literal_def`, `lookup_cmd_composition`) and to `scm-color.c` for `PARAM_COLOR`.
- Risks/study notes: parameter values live inside the smob and are directly bound into GDB command registration callbacks, so lifetime/GC protection is essential after registration; integer parameter handling supports special literals like `#:unlimited`/`#:auto` depending on type and must preserve exact range semantics; `set-func` and `show-func` run after conversion and can surface either user-facing or internal exceptions, with different reporting paths.
