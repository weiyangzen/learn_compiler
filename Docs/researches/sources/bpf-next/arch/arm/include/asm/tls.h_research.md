# Research: sources/bpf-next/arch/arm/include/asm/tls.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/tls.h`
Purpose: ARM TLS register switching support for hardware, emulated, and software TLS schemes. Key symbols/config: assembly macros `switch_tls_*`, config-derived `tls_emu`/`has_tls_reg`/`defer_tls_reg_update`, and C helpers `set_tls()`, `get_tpuser()`, `set_tpuser()`, `flush_tls()`. Dependencies/integration: used on context switch and user TLS setup; depends on TPIDRURO/TPIDRURW availability, kuser helpers, and SMP behavior. Risks/study notes: deferred hardware register update on SMP is subtle; comments explain the ordering between `thread_info` shadow state and CP15 TLS registers.
