# Research: sources/bpf-next/drivers/media/rc/keymaps/Kconfig

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/Kconfig`
- Purpose: Kconfig gate for building remote-controller keymap modules.
- Important symbols: `config RC_MAP`, `depends on RC_CORE`, `default y`.
- Dependencies/integration: enables the many `drivers/media/rc/keymaps/*.o` modules listed in the directory Makefile; help text also points to userspace `ir-keytable`/`v4l-utils` as an alternative source of maps.
- Risks/study notes: this is build plumbing only; the only policy choice is whether maps are built into the kernel/module tree versus loaded from userspace.
