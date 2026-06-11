# Research: sources/bpf-next/scripts/install.sh

Source group: `group-004188-4070d1a51504`
Grouped report: `Docs/researches/groups/group-004188-4070d1a51504_research.md`

## `sources/bpf-next/scripts/install.sh`
Purpose: generic `make install` dispatcher for kernel images. It validates `${KBUILD_IMAGE}` and `System.map`, creates `${INSTALL_PATH}` if needed, then `exec`s the first matching install helper from user, system, or arch-specific locations using the `installkernel` calling convention. Dependencies are shell environment variables from Kbuild: `KBUILD_IMAGE`, `INSTALL_PATH`, `INSTALLKERNEL`, `KERNELRELEASE`, `srctree`, `SRCARCH`. Integration role: thin glue between build output and distro/arch install scripts. Risk/study note: behavior is entirely delegated to external scripts, so exact install semantics are environment-specific.
