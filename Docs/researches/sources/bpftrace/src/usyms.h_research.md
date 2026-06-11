# Research: sources/bpftrace/src/usyms.h

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/usyms.h`
Declares the `Usyms` service abstraction, exposing `cache()` and `resolve()` and storing backend-specific caches keyed by executable or pid. It depends on BCC headers, optional Blazesym, and `elf_symbol` metadata. This header defines the runtime symbol-resolution subsystem boundary. Study note: the API returns `std::vector<std::string>` because Blazesym can emit inlined-frame expansions, unlike BCC’s single string.
