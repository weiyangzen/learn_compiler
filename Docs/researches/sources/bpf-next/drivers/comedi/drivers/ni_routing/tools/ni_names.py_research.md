# Research: sources/bpf-next/drivers/comedi/drivers/ni_routing/tools/ni_names.py

Source group: `group-001210-5e3b6f1bbdf1`
Grouped report: `Docs/researches/groups/group-001210-5e3b6f1bbdf1_research.md`

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/tools/ni_names.py`
- Purpose: builds bidirectional mappings between NI signal numeric values and readable symbolic names from `comedi_h`.
- Important symbols:
  - `ni_macros`: list of parameterized NI naming macros to enumerate (`NI_PFI`, `TRIGGER_LINE`, `NI_RTSI_BRD`, counters, etc.).
  - `get_ni_names()`: constructs `name_to_value` and `value_to_name`.
  - Explicitly seeds non-`NI_` names `PXI_Star` and `PXI_Clk10`.
- Behavior:
  - Enumerates macro instances by calling `f(i)` across the macro-defined range `0 .. f(-1)-f(0)`.
  - Adds static `NI_*` constants within the `NI_COUNTER_NAMES_MAX < v < NI_NAMES_BASE + NI_NUM_NAMES` range.
- Dependencies: imported generated `comedi_h`.
- Integration role: canonical name/value translator for CSV headers, sorting, and human-readable export.
- Risks:
  - Reverse map `value_to_name` will silently collapse aliases if multiple names share one numeric value.
  - Macro-range inference depends on the `f(-1)` convention from `comedi_h`.
- Study notes: this module is why the tooling can sort and label routes using the same numeric ordering the kernel uses.
