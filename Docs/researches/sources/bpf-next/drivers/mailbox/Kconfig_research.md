# Research: sources/bpf-next/drivers/mailbox/Kconfig

Source group: `group-002070-10deedb36752`
Grouped report: `Docs/researches/groups/group-002070-10deedb36752_research.md`

## `sources/bpf-next/drivers/mailbox/Kconfig`
- Purpose: top-level configuration menu for mailbox controller support, defining controller/test client symbols and their dependencies/defaults.
- Key symbols/config: `menuconfig MAILBOX`, per-driver `config` entries like `ARM_MHU`, `ARM_MHU_V2`, `QCOM_IPCC`, `RISCV_SBI_MPXY_MBOX`, and test/config-only options like `MAILBOX_TEST`.
- Dependencies/integration: drives which objects from `drivers/mailbox/Makefile` are built; many entries are gated by architecture, OF, ACPI, or `COMPILE_TEST`.
- Risks/study notes: this file mixes `bool` and `tristate` symbols, so build/link expectations differ per driver. Some defaults are arch-tied (`default ARCH_K3`, `default RISCV`), which matters when mapping config to produced modules.
