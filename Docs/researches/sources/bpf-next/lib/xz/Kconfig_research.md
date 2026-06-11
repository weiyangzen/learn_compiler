# Research: sources/bpf-next/lib/xz/Kconfig

Source group: `group-003988-7d48385165d9`
Grouped report: `Docs/researches/groups/group-003988-7d48385165d9_research.md`

## `sources/bpf-next/lib/xz/Kconfig`
- Purpose: Kconfig surface for the in-kernel XZ decoder and optional BCJ/MicroLZMA/test features.
- Important symbols/configuration: `CONFIG_XZ_DEC` enables the decoder and selects `CRC32`; per-arch BCJ toggles (`CONFIG_XZ_DEC_X86`, `..._POWERPC`, `..._ARM`, `..._ARMTHUMB`, `..._ARM64`, `..._SPARC`, `..._RISCV`) all select `XZ_DEC_BCJ`; `CONFIG_XZ_DEC_MICROLZMA` enables MicroLZMA support; `CONFIG_XZ_DEC_TEST` builds the tester module.
- Dependencies/config: `XZ_DEC_TEST` depends on `XZ_DEC`. Most BCJ options default `y` behind `EXPERT`.
- Integration role: controls which decoder code paths and exported APIs exist, directly shaping `xz_private.h` feature macros and the object list in the Makefile.
- Risks: disabling a BCJ backend changes accepted `.xz` filter chains. `MICROLZMA` is opt-in and intended for special consumers like EROFS.
- Study notes: this file is the feature map for the whole `lib/xz` subtree; read it before the C sources.
