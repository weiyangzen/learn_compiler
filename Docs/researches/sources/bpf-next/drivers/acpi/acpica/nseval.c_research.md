# Research: sources/bpf-next/drivers/acpi/acpica/nseval.c

Source group: `group-001025-d35f2e78bb87`
Grouped report: `Docs/researches/groups/group-001025-d35f2e78bb87_research.md`

## `sources/bpf-next/drivers/acpi/acpica/nseval.c`
- Purpose: central object/method evaluation routine for namespace nodes.
- Important symbols: `acpi_ns_evaluate`; key info fields include `node`, `prefix_node`, `relative_pathname`, `parameters`, `return_object`, `predefined`, `full_pathname`.
- Dependencies: namespace lookup, predefined matching, argument validators, interpreter entry/exit, method executor `acpi_ps_execute_method`, node-to-value resolver `acpi_ex_resolve_node_to_value`, return-value checker.
- Integration role: main execution gateway used by public evaluation APIs and many internal helpers such as sleep-type extraction and `_INI` invocation.
- Risks: distinguishes methods vs data objects vs non-evaluable types; returns control status `AE_CTRL_RETURN_VALUE` internally then normalizes it; interpreter locking is required even for non-method object resolution due to possible OpRegion access.
- Study notes: method aliases are dereferenced before execution to preserve correct scope; `full_pathname` is allocated for diagnostics and always freed at cleanup; excessive caller arguments are truncated to `ACPI_METHOD_NUM_ARGS`.
