# Research: sources/bpf-next/arch/um/drivers/harddog_user.c

Source group: `group-000897-8b057a32112a`
Grouped report: `Docs/researches/groups/group-000897-8b057a32112a_research.md`

## `sources/bpf-next/arch/um/drivers/harddog_user.c`
Purpose: spawns and manages the host `uml_watchdog` helper.

Important symbols/configuration: `pre_exec()` wires helper stdio to pipes; `start_watchdog()` chooses `-mconsole <sock>` or `-pid <pid>` invocation, spawns `/usr/bin/uml_watchdog`, and waits for a one-byte readiness signal; `ping_watchdog()` writes newline keepalives.

Dependencies/integration: used only by `harddog_kern.c`; relies on `run_helper`, `helper_wait`, and `os_pipe`.

Risks/study notes: helper path is hard-coded to `/usr/bin/uml_watchdog`. The comment notes `os_getpid()` is not SMP-correct. Readiness signaling is fragile if the helper protocol changes.
