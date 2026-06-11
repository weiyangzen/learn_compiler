# Research: sources/bpf-next/tools/include/nolibc/crt.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/nolibc/crt.h`
Purpose: minimal C runtime bootstrap from `_start` to `main`, including constructor/destructor arrays and environment/auxv discovery.

Important symbols/configuration: weak globals `environ`, `_auxv`, `_start_c()`, init/fini array symbols, program-invocation-name setup.

Dependencies/integration: included by arch entrypoint headers; relies on `compiler.h`, `strrchr`, `exit`, and `__stack_chk_init`.

Risks/study notes: stack layout parsing is explicit and central. Constructor ordering matches usual preinit/init/fini semantics; if runtime is disabled (`NOLIBC_NO_RUNTIME`), all of this disappears.
