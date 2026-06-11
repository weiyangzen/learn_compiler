# Research: sources/bpf-next/drivers/hsi/Kconfig

Source group: `group-001873-b8db902c8944`
Grouped report: `Docs/researches/groups/group-001873-b8db902c8944_research.md`

## `sources/bpf-next/drivers/hsi/Kconfig`
Purpose: top-level Kconfig entry for HSI support.

Important symbols/configuration: `menuconfig HSI` creates the subsystem gate; `HSI_BOARDINFO` is an internal bool defaulting to `y`; subordinate menus are pulled in from `drivers/hsi/controllers/Kconfig` and `drivers/hsi/clients/Kconfig`.

Dependencies: Kconfig language only; no code symbols here.

Integration role: this file controls whether the HSI core and its client/controller trees are buildable. `HSI_BOARDINFO` is selected implicitly once `HSI` is enabled and feeds the Makefile composition.

Risks: minimal; the main thing to note is that everything under `drivers/hsi` is gated by `CONFIG_HSI`.

Study notes: useful as the entry point for tracing which HSI pieces can be built, but behavior is deferred to the subordinate Kconfig files and Makefiles.
