# Research: sources/bpf-next/scripts/gcc-plugins/Kconfig

Source group: `group-004185-cff8d419c085`
Grouped report: `Docs/researches/groups/group-004185-cff8d419c085_research.md`

## `sources/bpf-next/scripts/gcc-plugins/Kconfig`
- Purpose: Kconfig entry point for enabling GCC plugin support in kernel builds.
- Important symbols/configuration: `HAVE_GCC_PLUGINS` is arch-selected; `GCC_PLUGINS` depends on GCC and existence of `plugin-version.h` in the compiler plugin include dir; `GCC_PLUGIN_LATENT_ENTROPY` exposes one concrete plugin option.
- Dependencies: Kbuild `success`/`shell` functions and compiler layout conventions.
- Integration role: policy/configuration gate that decides whether the build system should compile and load GCC plugins.
- Risks and study notes: availability test is path-existence based, so a dummy or incomplete plugin include tree can satisfy it; only visible plugin option here is latent entropy, but `Makefile` is generic for more plugins.
