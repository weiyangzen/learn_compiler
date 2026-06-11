# Research: sources/bpf-next/include/linux/kallsyms.h

Source group: `group-003768-b425379879ac`
Grouped report: `Docs/researches/groups/group-003768-b425379879ac_research.md`

## `sources/bpf-next/include/linux/kallsyms.h`
- Purpose: kernel symbol lookup/formatting interface, with helpers for deciding whether an address is symbolizable and stubs when `CONFIG_KALLSYMS` is off.
- Important symbols: `kallsyms_lookup_name()`, `kallsyms_lookup()`, `kallsyms_on_each_symbol()`, `sprint_symbol*()`, `lookup_symbol_name()`, `KSYM_NAME_LEN`, `KSYM_SYMBOL_LEN`.
- Dependencies: modules, mm, build-id, kernel text-section helpers from `<asm/sections.h>`, and optional function descriptor handling.
- Integration role: consumed by debugging, tracing, oops reporting, module lookup, and KDB/KGDB-adjacent tooling.
- Risks:
  - symbol visibility is policy-controlled by `kallsyms_show_value()`;
  - descriptor-based architectures require dereferencing through module/kernel descriptor helpers before symbol matching.
- Study notes: `is_ksym_addr()` behavior changes with `CONFIG_KALLSYMS_ALL`; without it, many non-text kernel addresses are intentionally excluded.
