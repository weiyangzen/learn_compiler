# Research: sources/bpf-next/drivers/mailbox/Makefile

Source group: `group-002070-10deedb36752`
Grouped report: `Docs/researches/groups/group-002070-10deedb36752_research.md`

## `sources/bpf-next/drivers/mailbox/Makefile`
- Purpose: maps mailbox Kconfig symbols to concrete object files.
- Key symbols/config: `obj-$(CONFIG_MAILBOX) += mailbox.o`, per-driver mappings, and the notable `CONFIG_ARM_MHU` pairing of both `arm_mhu.o` and `arm_mhu_db.o`.
- Dependencies/integration: is the build-side bridge from `Kconfig` to linked objects/modules; module names follow object filenames unless combined elsewhere by kbuild rules.
- Risks/study notes: a single config symbol can enable multiple implementations (`ARM_MHU` builds both classic and doorbell variants). This file is the quickest way to confirm whether a feature lives under a shared or distinct Kconfig gate.
