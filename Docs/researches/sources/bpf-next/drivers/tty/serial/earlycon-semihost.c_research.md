# Research: sources/bpf-next/drivers/tty/serial/earlycon-semihost.c

Source group: `group-003381-af43651432d7`
Grouped report: `Docs/researches/groups/group-003381-af43651432d7_research.md`

## `sources/bpf-next/drivers/tty/serial/earlycon-semihost.c`
- Very small semihosting earlycon backend that routes early boot console text through `smh_putc`.
- Key symbols: `smh_write`, `early_smh_setup`, and `EARLYCON_DECLARE(smh, ...)`.
- Dependencies/integration: `asm/semihost.h` and generic `uart_console_write`; no MMIO or baud parsing logic is needed here.
- Risks/study notes: output-only and entirely dependent on semihost availability in the execution environment; setup unconditionally installs the write hook.
