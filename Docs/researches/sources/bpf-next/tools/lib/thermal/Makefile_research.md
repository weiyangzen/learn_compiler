# Research: sources/bpf-next/tools/lib/thermal/Makefile

Source group: `group-004430-7b1fd952778e`
Grouped report: `Docs/researches/groups/group-004430-7b1fd952778e_research.md`

## `sources/bpf-next/tools/lib/thermal/Makefile`
Purpose: builds `libthermal` as both static and versioned shared libraries, installs headers and pkg-config metadata, and wires in the kernel UAPI thermal header. Important configuration: version triplet `0.0.1`, `-fvisibility=hidden` plus exported ABI via `libthermal.map`, libnl include discovery via `pkg-config`, and symlinked `tools/include/uapi/linux/thermal.h`. Dependencies/integration: depends on libnl and shared tool makefiles; produces `libthermal.so`, `libthermal.a`, and `libthermal.pc`. Risks/study notes: there is a visible typo `CFGLAS` where linker flags were likely intended, so those assignments are probably dead; the build also mutates the source tree via `ln -sf` for the UAPI header symlink.
