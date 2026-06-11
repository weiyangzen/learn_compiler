# Research: sources/bpf-next/arch/riscv/kernel/sbi_ecall.c

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/sbi_ecall.c`
Contains the low-level SBI ecall wrappers. `__sbi_base_ecall()` issues base-extension queries and maps SBI errors into Linux errno space; `__sbi_ecall()` is the raw inline-assembly path that loads arguments into `a0`-`a7`, executes `ecall`, and returns `struct sbiret`.

It also emits tracepoints around each SBI call with `trace_sbi_call()` and `trace_sbi_return()`. Integration role is the single ABI crossing point to supervisor firmware. Risk is entirely ABI-sensitive: register ordering, clobber rules, and tracing hooks must remain exact.
