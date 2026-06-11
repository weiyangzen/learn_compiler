# Research: sources/bpf-next/arch/nios2/boot/install.sh

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/nios2/boot/install.sh`
- Purpose/integration: `make install` helper for Nios II, copying the kernel image and System.map into the install path and rotating old files.
- Key symbols/deps: moves `vmlinuz` to `vmlinuz.old`, `System.map` to `System.old`, writes new files, and calls `sync`.
- Risks/study notes: variables are unquoted, so whitespace in paths would be unsafe.
