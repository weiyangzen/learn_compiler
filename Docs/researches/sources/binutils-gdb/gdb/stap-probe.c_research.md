# Research: sources/binutils-gdb/gdb/stap-probe.c

Source group: `group-000357-302e6e1a06f5`
Grouped report: `Docs/researches/groups/group-000357-302e6e1a06f5_research.md`

## `sources/binutils-gdb/gdb/stap-probe.c`
- Purpose: SystemTap static probe support for GDB, including probe discovery from ELF SDT notes, lazy parsing of probe arguments, argument evaluation/agent-expression compilation, semaphore manipulation, and `info probes stap`.
- Important symbols: `stap_static_probe_ops` implements the `static_probe_ops` interface; `stap_probe` stores provider/name/address/semaphore/argument state; `parse_arguments` and the `stap_parse_argument_*` helpers build GDB expression trees for probe operands; `handle_stap_probe` decodes ELF note payloads; `stap_modify_semaphore` updates semaphore counters; `stap_maker_map` binds opcodes to expression node factories.
- Dependencies: probe framework, expression builder/operations, ELF/BFD note data, architecture hooks (`gdbarch_stap_*`), user register mapping, agent-expression generation, and CLI registration.
- Integration role: bridges ELF SDT metadata and GDB’s generic probe framework so users can list probes, inspect/evaluate arguments, and arm/disarm semaphores.
- Risks: the parser is hand-written and architecture-hook-heavy, so unsupported or slightly unusual operand syntaxes fail hard. `get_arg_by_number` checks `n > m_parsed_args.size()` instead of `>=`, so index `size()` would pass the guard and then index past the vector. Semaphore updates intentionally ignore races with other tooling.
- Study notes: read this as two halves: ELF probe ingestion and operand-expression parsing. The parser builds regular GDB expression trees, not a separate evaluator.
