# Research: sources/bpf-next/include/linux/init.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/init.h`
Purpose: core kernel initialization annotation and initcall framework header.  
Important symbols: section annotations (`__init`, `__exit`, `__meminit`, `__ref*`), initcall types and declarations, initcall registration macros across boot phases, `__setup`/`early_param` boot-arg plumbing, and `THIS_MODULE` definition for built-in vs module code.  
Dependencies/integration: foundational for linker sections, boot ordering, modpost section mismatch checks, LTO handling, and early command-line parsing.  
Risks/study notes: this header encodes many build/link-time invariants; misuse of init/exit annotations can create section mismatch bugs or discarded-code references that only surface at build/runtime.
