# Research: sources/bpf-next/drivers/tty/serial/earlycon-riscv-sbi.c

Source group: `group-003381-af43651432d7`
Grouped report: `Docs/researches/groups/group-003381-af43651432d7_research.md`

## `sources/bpf-next/drivers/tty/serial/earlycon-riscv-sbi.c`
- Minimal earlycon backend for RISC-V SBI consoles, selecting either legacy SBI v0.1 putchar or debug console extension writes.
- Key symbols: `sbi_putc`, `sbi_0_1_console_write`, `sbi_dbcn_console_write`, and `early_sbi_setup` registered with `EARLYCON_DECLARE(sbi, ...)`.
- Dependencies/integration: `asm/sbi.h`, `uart_console_write`, and runtime selection via `sbi_debug_console_available` plus `CONFIG_RISCV_SBI_V01`.
- Risks/study notes: output-only implementation; `sbi_dbcn_console_write` stops on negative return and does not retry alternate backends; setup fails with `-ENODEV` if neither SBI path is available.
