# Research: sources/bpf-next/arch/mips/sgi-ip22/ip22-berr.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip22/ip22-berr.c`
- Purpose: baseline IP22 bus-error reporting and trap integration.
- Key symbols: saved error registers (`cpu_err_stat`, `gio_err_stat`, etc.), `save_and_clear_buserr()`, `print_buserr()`, `ip22_be_interrupt()`, `ip22_be_handler()`, `ip22_be_init()`.
- Dependencies/integration: consumes globals initialized by other IP22 code (`sgimc`, `sgioc`, `sgint`, `hpc3c0`), installs a MIPS bus-error handler with `mips_set_be_handler()`, and escalates fatal cases through `die_if_kernel()` / `force_sig(SIGBUS)`.
- Risks/study notes: the interrupt path is intentionally fatal after logging. Error-state registers are cleared immediately after snapshotting, so later debugging must rely on the captured software copies.
