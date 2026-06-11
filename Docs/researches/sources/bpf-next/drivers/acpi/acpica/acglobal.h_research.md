# Research: sources/bpf-next/drivers/acpi/acpica/acglobal.h

Source group: `group-001019-03bffc4238d0`
Grouped report: `Docs/researches/groups/group-001019-03bffc4238d0_research.md`

## `sources/bpf-next/drivers/acpi/acpica/acglobal.h`
- Purpose: declarations and initializers for ACPICA global variables.
- Important symbols/config: root table globals, integer-width globals, mutex/spinlock globals, caches, global handlers, owner-ID allocator state, namespace roots, debugger/disassembler flags, event/GPE globals, application-only globals.
- Dependencies: macros `ACPI_GLOBAL` and `ACPI_INIT_GLOBAL` determine storage/initialization model; many types come from `aclocal.h` and related headers.
- Integration role: this is the shared state backbone for ACPICA; nearly every subsystem reads or mutates some portion of it.
- Risks: very high coupling and heavy compile-time variability; many globals exist only under certain feature flags, so call sites must align with config; concurrency correctness depends on the separate lock globals being used consistently.
- Study notes: the section comments are useful boundaries: tables, locking, miscellaneous, namespace, interpreter/parser, hardware, events, debugger/disassembler, application support.
