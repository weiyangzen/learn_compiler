# Research: sources/bpf-next/arch/sh/boot/Makefile

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/boot/Makefile`
Purpose: top-level SH boot-image build rules for `zImage`, `romImage`, `uImage`, binary/srec outputs, and compression variants. Key symbols/config: `suffix_y` selection by `CONFIG_KERNEL_*`, computed `KERNEL_MEMORY`, `KERNEL_LOAD`, `KERNEL_ENTRY`, exported config offsets. Dependencies/integration: drives `compressed/` and `romimage/` sub-builds and standard kernel build helpers like `objcopy`, `uimage`, `gzip`, `lzma`, `xzkern`. Risks/study notes: address arithmetic is shell-evaluated from Kconfig constants, so wrong board memory config propagates directly into boot ABI/load addresses.
