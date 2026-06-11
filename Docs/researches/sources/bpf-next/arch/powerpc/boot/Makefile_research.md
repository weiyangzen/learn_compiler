# Research: sources/bpf-next/arch/powerpc/boot/Makefile

Source group: `group-000808-0e8bc6874e65`
Grouped report: `Docs/researches/groups/group-000808-0e8bc6874e65_research.md`

## `sources/bpf-next/arch/powerpc/boot/Makefile`
PowerPC boot-wrapper build system. It selects `BOOTCC`/`BOOTAR`, chooses 32-bit vs 64-bit wrapper ABI, applies boot-wrapper-safe compile flags, stages copied zlib/libfdt sources into the build dir, builds `wrapper.a` plus platform-specific objects, defines many wrapped image targets (`zImage`, `dtbImage`, `uImage`, `cuImage`, `treeImage`, `simpleImage`), and installs wrapper tooling/assets.

Dependencies span libfdt, zlib inflate sources, arch board wrappers, host tools (`addnote`, `hack-coff`, `mktree`), and the shell `wrapper` script. Integration role: it is the packaging layer turning `vmlinux` plus dtbs/initrds into firmware-specific bootable images. Risks/study points: copied-source staging is intentionally nontrivial; image target matrix is large and board-config driven; wrapper compilation forces no FPU/vector/pcrel/prefixed instructions.
