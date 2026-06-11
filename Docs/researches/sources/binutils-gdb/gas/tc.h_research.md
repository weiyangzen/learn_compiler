# Research: sources/binutils-gdb/gas/tc.h

Source group: `group-000212-04154dd0147c`
Grouped report: `Docs/researches/groups/group-000212-04154dd0147c_research.md`

## `sources/binutils-gdb/gas/tc.h`
- Purpose: machine-dependent assembler interface contract.
- Important symbols: target hooks such as `md_assemble`, `md_apply_fix`, `md_number_to_chars`, `md_estimate_size_before_relax`, `md_convert_frag`, `md_undefined_symbol`; target pseudo table `md_pseudo_table`.
- Dependencies: target backends must provide these hooks or rely on fallback defaults guarded by `#ifndef`.
- Integration role: defines the ABI between generic GAS core and architecture-specific implementations.
- Risks: behavior varies heavily by target; missing overrides fall back to generic stubs that may be incorrect for a backend unless intentionally supported.
- Study notes: many files in this subset call `md_number_to_chars` or `md_undefined_symbol`, so this header is the visible contract for those interactions.
