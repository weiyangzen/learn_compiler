# Research: sources/bpf-next/arch/mips/include/asm/stacktrace.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/asm/stacktrace.h`
- Declares unwind helpers and provides `prepare_frametrace()` to snapshot general-purpose registers and a synthetic PC into a `pt_regs` buffer for backtrace/debug paths.
- `CONFIG_KALLSYMS` gates real unwinding APIs vs stubbed fallback; inline asm relies on `PTR_LA`, `LONG_S/L`, `LONGSIZE`, `ptrace.h`, and `memset()` when symbols are unavailable.
- Risk/study note: the register dump order must match `pt_regs.regs[]`; incorrect asm stringification or layout drift will corrupt stack traces.
