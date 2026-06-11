# Research: sources/bpf-next/arch/sh/boot/compressed/Makefile

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/boot/compressed/Makefile`
Purpose: links the compressed-loader stub plus embedded compressed kernel payload. Key symbols/config: `OBJECTS`, `IMAGE_OFFSET`, `LDFLAGS_vmlinux`, `LDFLAGS_piggy.o`, `OBJCOPYFLAGS += -R .empty_zero_page`. Dependencies/integration: consumes shared lib shift helpers and emits `piggy.o` from `vmlinux.bin.$(suffix_y)` plus script. Risks/study notes: 32-bit and non-32-bit loaders compute different load offsets; stripping `.empty_zero_page` here is part of the boot image contract.
