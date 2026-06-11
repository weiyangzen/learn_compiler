# Research: sources/elfutils/libelf/Makefile.am

Source group: `group-004714-ac5f4814affd`
Grouped report: `Docs/researches/groups/group-004714-ac5f4814affd_research.md`

## `sources/elfutils/libelf/Makefile.am`
Build script for `libelf`: produces static/PIC archives plus the shared `libelf.so`, installs public headers, links against `libeu`, `zlib`, optional `zstd`, and pthreads, and defines an internal test `gelf_fsize_check`. Integration notes are the manifest generation for object reuse, explicit linker version-script usage, and shared-library symlink/install rules.
