# Research: sources/coccinelle/parsing_c/parsing_stat.ml

## Purpose
This module records parser quality metrics and heuristic usage counts. It summarizes per-file success/failure statistics, reports recurring problematic tokens, and maintains a large bank of global counters for specific CPP/GCC/typedef handling strategies.

## Important APIs/Data Structures
- `parsing_stat` record: filename, timeout flag, counts for correct/bad/commentized lines, and problematic line samples.
- `default_stat`: constructor for a fresh file-level stat block.
- Reporting functions: `print_parsing_stat_list`, `print_recurring_problematic_tokens`.
- Dozens of global `int ref` counters such as `nTypedefInfer`, `nIfdefPassing`, `nMacroExpand`, `nDefineExpr`, `nGccAttribute`, and `nNotParsedCorrectly`.
- `assoc_stat_number`: association list tying symbolic counter names to their refs.

## Control Flow
- `default_stat` initializes a file stat before parsing begins.
- Parse orchestration updates the mutable fields while processing each file.
- `print_parsing_stat_list` aggregates totals, timeout counts, and passed/commentized ratios, optionally printing verbose per-file detail.
- `print_recurring_problematic_tokens` builds a frequency table from recorded `problematic_lines` and prints the top recurring identifiers with surrounding source lines.

## Dependencies
- Uses `Common`, filesystem reads via `Common.cat_array`, and debug printing helpers.
- Reporting functions assume source files are still available on disk for contextual line extraction.

## Integration Points
- `parse_c.ml` allocates `default_stat` and mutates the resulting record during parsing.
- `parsing_hacks.ml` increments the global heuristic counters whenever a specific workaround fires.
- Higher-level tooling can inspect printed stats to evaluate parser coverage and heuristic cost.

## Risks
- Global counters are process-wide and mutable, so they are not isolated per parse job.
- Percentage calculations assume non-zero totals; callers should avoid empty stat lists.
- Diagnostic context lookup can fail if source files are missing or unreadable when reporting later.

## Test/Build Signals
- The explicit counter catalog is a strong observability signal for parser behavior.
- There are no automated assertions in the file; it is an instrumentation/reporting layer.
