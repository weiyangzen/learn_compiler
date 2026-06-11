# Research: sources/bpf-next/arch/um/drivers/random.c

Source group: `group-000897-8b057a32112a`
Grouped report: `Docs/researches/groups/group-000897-8b057a32112a_research.md`

## `sources/bpf-next/arch/um/drivers/random.c`
Purpose: host `/dev/random` bridge exposed as a hardware RNG driver inside UML.

Important symbols/configuration: `rng_dev_read()` blocks by waiting on a SIGIO-backed completion when `os_read_file` returns `-EAGAIN`; `random_interrupt()` completes waiters; init opens `/dev/random`, installs an IRQ, marks SIGIO as broken, and registers `struct hwrng`.

Dependencies/integration: uses `um_request_irq`, `add_sigio_fd`, `ignore_sigio_fd`, `deactivate_fd`, and hwrng core APIs.

Risks/study notes: there are two cleanup paths: module exit and `__uml_exitcall(cleanup)`, and both close `random_fd`; the intended lifecycle is subtle. The driver assumes host `/dev/random` supports the expected nonblocking/SIGIO behavior.
