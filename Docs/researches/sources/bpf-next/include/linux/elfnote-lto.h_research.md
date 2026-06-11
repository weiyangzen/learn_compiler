# Research: sources/bpf-next/include/linux/elfnote-lto.h

Source group: `group-003755-b76eda84cea8`
Grouped report: `Docs/researches/groups/group-003755-b76eda84cea8_research.md`

## `sources/bpf-next/include/linux/elfnote-lto.h`
Single-purpose metadata note header. It defines note type `LINUX_ELFNOTE_LTO_INFO` and emits `BUILD_LTO_INFO` as an ELF note with desc `1` when `CONFIG_LTO` is enabled, else `0`. Dependency is the generic ELF note macro layer in `linux/elfnote.h`. Integration role is build provenance embedded into the kernel image/PT_NOTE segment for tooling or post-build inspection. Risk is minimal; it is compile-time metadata only.
