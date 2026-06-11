# Research: sources/bpf-next/arch/um/Makefile

Source group: `group-000897-8b057a32112a`
Grouped report: `Docs/researches/groups/group-000897-8b057a32112a_research.md`

## `sources/bpf-next/arch/um/Makefile`
Purpose: UML arch build glue. It selects defconfigs, sets include paths and compile/link flags, pulls in host/subarch make fragments, and exports link-script inputs for UML-specific `vmlinux` linking.

Important symbols/configuration: `KBUILD_DEFCONFIG` depends on `SUBARCH`/host `uname -m`; `HEADER_ARCH` normalizes x86 variants; `KBUILD_CFLAGS` injects symbol remaps like `-Derrno=kernel_errno`, `-Dstrrchr=kernel_strrchr`, `-Dlongjmp=kernel_longjmp`; `USER_CFLAGS` strips kernel-only defines for host-side helper code; `CFLAGS_vmlinux` exports UML link flags and wrappers.

Dependencies/integration: includes `arch/um/Makefile-skas`, `arch/$(HEADER_ARCH)/Makefile.um`, and `arch/um/Makefile-os-Linux`. Driver/helper code relies on these remapped symbols and mixed host/kernel compilation modes.

Risks/study notes: the symbol remapping is ABI-relevant for host-libc coexistence; missing it can produce link collisions or macro breakage. `SHELL := bash` is a hard requirement for some build steps. Static vs dynamic link flags are selected indirectly by Kconfig, not here.
