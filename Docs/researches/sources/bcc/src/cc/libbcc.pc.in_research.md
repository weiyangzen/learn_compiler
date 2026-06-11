# Research: sources/bcc/src/cc/libbcc.pc.in

Source group: `group-000073-8fa11a25c3da`
Grouped report: `Docs/researches/groups/group-000073-8fa11a25c3da_research.md`

## `sources/bcc/src/cc/libbcc.pc.in`
Purpose: pkg-config template for installing `libbcc` consumer metadata. Important configuration variables are `prefix`, `libdir`, `includedir`, `compatdir`, `Name`, `Version`, `Libs`, and `Cflags`; consumers get both `-I${includedir}` and `-I${compatdir}`. Dependencies are CMake substitution variables like `@CMAKE_INSTALL_PREFIX@`, `@CMAKE_INSTALL_LIBDIR@`, and `@REVISION@`. Integration role: build/install packaging rather than runtime code, but it controls how downstream projects find BCC headers and library linkage. Risk: if install layout changes without updating this template, downstream pkg-config consumers will compile against wrong include paths.
