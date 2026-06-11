# Research: sources/bpf-next/arch/powerpc/boot/devtree.c

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/devtree.c`
Purpose: generic device-tree manipulation and address translation helpers for bootwrapper fixups. Key symbols: `dt_fixup_memory()`, `dt_fixup_cpu_clocks()`, MAC fixup helpers, `dt_get_reg_format()`, `dt_xlate_reg()`, `dt_xlate_addr()`, `dt_is_compatible()`, `dt_get_virtual_reg()`. Dependencies: abstract DT ops from `ops.h`, endian helpers from `of.h`, shared static `prop_buf`. Role: core library every platform file uses to patch FDT properties and map `reg`/`ranges` to physical/virtual addresses. Risks/study: translation logic explicitly excludes PCI-special encodings and only tracks range starts, not whole interval semantics; shared `prop_buf` also makes the helpers non-reentrant.
