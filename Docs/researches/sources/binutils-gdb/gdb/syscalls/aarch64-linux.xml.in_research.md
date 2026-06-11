# Research: sources/binutils-gdb/gdb/syscalls/aarch64-linux.xml.in

Source group: `group-000361-dc6da00e4d32`
Grouped report: `Docs/researches/groups/group-000361-dc6da00e4d32_research.md`

## `sources/binutils-gdb/gdb/syscalls/aarch64-linux.xml.in`
- Purpose: editable/generated-source template for the AArch64 syscall table before defaults/classification are applied.
- Important data: contains the same syscall names/numbers as the final XML but no `groups` attributes. It keeps sparse numbering and recent syscalls through `removexattrat=466`.
- Dependencies/integration: declares `<!DOCTYPE feature SYSTEM "gdb-syscalls.dtd">` while using a `<syscalls_info>` root; the final generated XML switches to `<!DOCTYPE syscalls_info ...>`, so the XSLT stage is doing structural cleanup in addition to adding defaults/groups.
- Risks/study notes: this file is the likely hand-maintained or imported kernel-facing source of truth for numbering. Any edits to classification should probably happen in defaults/XSL, not here. The DOCTYPE/root mismatch is worth remembering when debugging generation issues.
