# Research: sources/bpf-next/arch/parisc/include/uapi/asm/statfs.h

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/include/uapi/asm/statfs.h`
Purpose: PA-RISC `statfs` word-size selection.

Important symbols/configuration:
- Sets `__statfs_word` to `long` before including generic header.

Dependencies/integration:
- Shapes exported `statfs` layout.

Risks/study notes:
- Minimal header, but width choice matters for UAPI structure layout.
