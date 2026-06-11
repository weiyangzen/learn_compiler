# Research: sources/binutils-gdb/gold/common.cc

Source group: `group-000430-0f0e2c618fd7`
Grouped report: `Docs/researches/groups/group-000430-0f0e2c618fd7_research.md`

## `sources/binutils-gdb/gold/common.cc`
- Purpose: schedules and performs allocation of common symbols into BSS-like output sections, including TLS/small/large common variants and incremental-link special handling.
- Important symbols:
  - `Allocate_commons_task::{is_runnable,locks,run}`: a workqueue task wrapper that waits on a blocker token and then calls `Symbol_table::allocate_commons`.
  - `Sort_commons<size>`: ordering policy for commons by size or alignment, with name tie-breaker for stability.
  - `Symbol_table::allocate_commons`: picks sort policy from `--sort-common`, dispatches by target word size.
  - `Symbol_table::do_allocate_commons<size>` / `do_allocate_commons_list<size>`: filter resolved/non-common symbols, sort, create/find output sections, allocate offsets, and record mapfile entries.
- Dependencies/configuration:
  - Uses global `parameters` for CLI option state, target size, incremental mode, and target-specific flags for small/large common sections.
  - Uses `Layout`, `Output_section`, `Output_data_space`, `Mapfile`, and `Symbol_table` internals.
- Integration role: this is the point where tentative/common definitions become concrete storage in output sections such as `.bss`, `.tbss`, `.sbss`, and `.lbss`.
- Risks:
  - Duplicate symbols can remain in common lists because of forwarder resolution timing; code handles it defensively by rechecking `is_common()`.
  - In incremental mode, failure to allocate from the output section free list triggers `gold_fallback`, forcing a more expensive relink path.
  - Sorting by alignment depends on `value()` of common symbols meaning alignment; that assumption is implicit and should be kept in mind when reading symbol semantics elsewhere.
- Study notes: normal linking builds a fresh `Output_data_space`; incremental mode instead allocates directly from existing section free space, which is the main behavioral split in this file.
