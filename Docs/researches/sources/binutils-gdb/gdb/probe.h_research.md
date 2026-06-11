# Research: sources/binutils-gdb/gdb/probe.h

Source group: `group-000338-7f2c8613acc5`
Grouped report: `Docs/researches/groups/group-000338-7f2c8613acc5_research.md`

## `sources/binutils-gdb/gdb/probe.h`
- Purpose: declares the backend/frontend contract for static probes.
- Main types: `static_probe_ops` defines backend-wide operations (`is_linespec`, `get_probes`, `type_name`, optional `can_enable`, extra info columns). `probe` defines per-probe behavior such as relocation, argument counting/evaluation, agent-expression compilation, semaphore hooks, enable/disable, and extra table values.
- Data model: a probe stores generic metadata only: name, provider, unrelocated text-relative address, and architecture. Relocation is deferred through `get_relocated_address(objfile)`.
- Binding model: `bound_probe` pairs a `probe*` with its defining `objfile*`, because probes themselves are program-space independent while actual use requires relocation context.
- Public integration points: linespec decoding (`probe_linespec_to_static_ops`, `parse_probes`), PC lookup (`find_probe_by_pc`), objfile scanning (`find_probes_in_objfile`), `info probes` support, `_probe_arg*` helpers, and ignore-filter query `ignore_probe_p`.
- Dependencies: symtab/linespec/frame/value/agent-expression code are all implied by the API surface.
- Risks/study notes: backend authors must keep `gen_info_probes_table_header` and `gen_info_probes_table_values` aligned in count/order, and must ensure probe objects remain valid as long as objfile-owned probe vectors are exposed.
