# Research: sources/bpf-next/fs/isofs/Makefile

Source group: `group-003595-aaee9f6b0350`
Grouped report: `Docs/researches/groups/group-003595-aaee9f6b0350_research.md`

## `sources/bpf-next/fs/isofs/Makefile`
Purpose: build composition for the ISO9660 filesystem. Important configuration: `isofs.o` is assembled from `namei.o inode.o dir.o util.o rock.o export.o`, with conditional `joliet.o` and `compress.o` under `CONFIG_JOLIET` / `CONFIG_ZISOFS`. Dependencies/integration: mirrors Kconfig feature toggles and makes compression/Joliet optional compile-time slices. Risks/study notes: core functionality does not require Joliet or zisofs; those codepaths are fully compile-gated.
