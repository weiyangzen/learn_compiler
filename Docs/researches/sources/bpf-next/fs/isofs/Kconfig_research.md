# Research: sources/bpf-next/fs/isofs/Kconfig

Source group: `group-003595-aaee9f6b0350`
Grouped report: `Docs/researches/groups/group-003595-aaee9f6b0350_research.md`

## `sources/bpf-next/fs/isofs/Kconfig`
Purpose: declares ISO9660 filesystem build options and optional Joliet / zisofs support. Important configuration: `CONFIG_ISO9660_FS` selects `BUFFER_HEAD`; `CONFIG_JOLIET` depends on ISO9660 and selects `NLS`; `CONFIG_ZISOFS` depends on ISO9660 and selects `ZLIB_INFLATE`. Dependencies/integration: controls whether `joliet.o` and `compress.o` participate in the filesystem build and whether NLS/zlib paths are available at runtime. Risks/study notes: help text documents module name `isofs`; zisofs is Linux-specific and read-only decompression support.
