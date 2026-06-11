# Research: sources/bpftrace/src/globalvars.cpp

Source group: `group-004693-7f4c58ec77f1`
Grouped report: `Docs/researches/groups/group-004693-7f4c58ec77f1_research.md`

## `sources/bpftrace/src/globalvars.cpp`
- Purpose: manages BPF global-variable metadata, CLI named-parameter parsing, BTF-based section offset discovery, and map initial-value patching.
- Important symbols: `find_btf_var_offsets()` maps variable names to offsets inside BTF-described data sections; `update_global_vars_rodata()` writes initial values into `.rodata`; `update_global_vars_custom_rw_section()` resizes per-CPU-style RW sections; `GlobalVars::get_named_param_vals()` parses and type-checks `--param[=value]`.
- Dependencies: libbpf/btf APIs, `RequiredResources`, `Config`, `util::to_int/to_uint`, boolean-string helpers, `FatalUserException`, logging.
- Integration role: connects compile-time generated BPF globals with runtime configuration and resource sizing before program load.
- Risks: string writes use `strncpy(var, val.c_str(), val.size() + 1)` with no local bounds check, so safety depends on earlier sizing/validation not shown here; RW section logic assumes exactly one variable per custom section and offset zero.
- Study notes: some globals are resource-sized buffers whose `SizedType` depends on `RequiredResources`; `NUM_CPUS`, `MAX_CPU_ID`, and `CHILD_PID` are injected automatically at update time.
