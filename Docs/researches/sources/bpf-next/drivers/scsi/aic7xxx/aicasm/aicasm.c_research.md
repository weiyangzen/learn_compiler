# Research: sources/bpf-next/drivers/scsi/aic7xxx/aicasm/aicasm.c

Source group: `group-003175-02b13478de3e`
Grouped report: `Docs/researches/groups/group-003175-02b13478de3e_research.md`

## `sources/bpf-next/drivers/scsi/aic7xxx/aicasm/aicasm.c`
- Purpose: main program for the firmware assembler; parses assembly/macro input, manages scopes/patches/critical sections, and emits C arrays/listings/register metadata.
- Important symbols/config: global lists `seq_program`, `patches`, `cs_tailq`, `scope_stack`, CLI options `-o/-r/-p/-i/-l/-I/-d`, `back_patch()`, `output_code()`, `output_listing()`, `process_scope()`, `emit_patch()`.
- Dependencies/integration: depends on parser/scanner globals (`yyparse`, `yyin`, `yylineno`, `yyfilename`), symbol-table APIs, and instruction/scope definitions from `aicasm_*` headers.
- Notable behavior: converts parsed instructions into `seqprog[]`, patch-function wrappers, `patches[]`, and critical-section tables; listing mode can interactively ask for conditional patch outcomes.
- Risks/study notes: lots of global mutable state and fatal `stop()` exits; patch emission logic is depth-first and relies on `process_scope()` bookkeeping, so conditional assembly correctness lives here.
