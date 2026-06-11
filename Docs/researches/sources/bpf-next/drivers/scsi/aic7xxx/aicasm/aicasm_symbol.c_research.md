# Research: sources/bpf-next/drivers/scsi/aic7xxx/aicasm/aicasm_symbol.c

Source group: `group-003175-02b13478de3e`
Grouped report: `Docs/researches/groups/group-003175-02b13478de3e_research.md`

## `sources/bpf-next/drivers/scsi/aic7xxx/aicasm/aicasm_symbol.c`
- Purpose: symbol table implementation for the assembler, plus code generation of register/debug metadata.
- Important symbols/config: `symtable_open/close/get`, `symbol_create/delete`, `symlist_*`, `symtable_dump()`, register dump emitters, DB-backed `symtable`.
- Dependencies/integration: uses generated `aicdb.h` Berkeley DB compatibility API and definitions from `aicasm_symbol.h`/`aicasm.h`; `symtable_dump()` emits headers consumed by the driver build.
- Notable behavior: unresolved lookups auto-create `UNINITIALIZED` symbols; dump pass sorts registers/fields/constants/exported labels and generates both `#define`s and optional register pretty-printer functions.
- Risks/study notes: database stores raw pointers to heap objects, so lifetime is process-local only; symbol reference counts are incremented on every lookup and drive some “used/not used” reporting, not ownership.
