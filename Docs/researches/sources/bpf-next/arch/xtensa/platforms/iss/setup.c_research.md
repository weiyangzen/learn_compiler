# Research: sources/bpf-next/arch/xtensa/platforms/iss/setup.c

Source group: `group-000958-5d0667b87d22`
Grouped report: `Docs/researches/groups/group-000958-5d0667b87d22_research.md`

## `sources/bpf-next/arch/xtensa/platforms/iss/setup.c`
- Purpose: ISS platform setup, command-line import from simulator host, and reboot/poweroff/panic exit behavior.
- Key symbols/config: `platform_setup()` fetches `argc/argv` through simcalls, rebuilds the kernel command line, registers panic notifier, and installs sys-off handlers. `iss_restart()` delegates to `cpu_reset()`, while poweroff/panic exit via `simc_exit()`.
- Dependencies/integration: called from generic Xtensa `setup.c` platform hook path; depends on `simcall.h`, sys-off API, and panic notifier chain.
- Risks/study notes: command-line reconstruction trusts simulator-provided argv sizing. This file is the main bridge from Linux lifecycle events back into the simulator environment.
