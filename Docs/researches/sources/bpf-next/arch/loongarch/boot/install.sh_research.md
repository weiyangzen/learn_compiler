# Research: sources/bpf-next/arch/loongarch/boot/install.sh

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/loongarch/boot/install.sh`
Purpose: `make install` helper for LoongArch kernels. Key items: classifies kernel image names (`vmlinux.elf`, `vmlinux.efi`, `vmlinuz.efi`), rotates old image/System.map/config files, and copies the new ones into the install path. Dependencies/integration: invoked by the top-level `install` target. Risks/study: shell quoting is minimal, so paths with spaces are not handled robustly.
