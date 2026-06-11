# Research: sources/binutils-gdb/gdb/probe.c

Source group: `group-000338-7f2c8613acc5`
Grouped report: `Docs/researches/groups/group-000338-7f2c8613acc5_research.md`

## `sources/binutils-gdb/gdb/probe.c`
- Purpose: generic frontend for static probes in GDB. It parses probe linespecs, finds probes across objfiles/program spaces, powers `info probes`, `enable/disable probes`, ignore filters, and `_probe_arg*` convenience variables.
- Key abstraction: `any_static_probe_ops` is the catch-all backend for generic `-p` / `-probe` linespecs. Real probe backends register themselves in `all_static_probe_ops` and implement `static_probe_ops`.
- Lookup flow: `parse_probes` splits `objfile:provider:name`, resolves matching probes via `parse_probes_in_pspace`, and returns `symtab_and_line` records with explicit PC, section, program space, probe pointer, and objfile.
- Listing/filtering: `collect_probes` applies regex filters over objfile/provider/name; `compare_probes` sorts by provider, name, address, then objfile; `info_probes_for_spops` builds a `ui_out` table with backend-specific extra columns supplied by `gen_info_probes_table_header` / `gen_info_probes_table_values`.
- Runtime integration: `find_probe_by_pc` maps current PC to a bound probe; `probe_safe_evaluate_at_pc` and `compute_probe_arg`/`compile_probe_arg` expose probe arguments to CLI and agent expressions via `_probe_argc` and `_probe_arg0`..`_probe_arg11`.
- Administrative controls: `enable_probes_command` / `disable_probes_command` call backend `enable`/`disable` only if `can_enable()` is true. `maintenance ignore-probes` maintains double-buffered compiled regex filters and optional verbose logging through `ignore_probe_p`.
- Dependencies: objfile symbol readers (`sym_probe_fns`), linespec/location parsing, regex support, frame/arch access, value evaluation, agent expression compilation, and `ui_out`.
- Risks/study notes: probe matching is linear over objfiles and probes; correctness depends on backend-supplied strings and column counts matching exactly. The ignore filter is global mutable state. `find_probe_by_pc` currently does exact relocated-address matching only.
