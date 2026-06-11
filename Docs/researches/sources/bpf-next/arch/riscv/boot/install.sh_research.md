# Research: sources/bpf-next/arch/riscv/boot/install.sh

Source group: `group-000855-c142b145cda8`
Grouped report: `Docs/researches/groups/group-000855-c142b145cda8_research.md`

## `sources/bpf-next/arch/riscv/boot/install.sh`
Purpose: `make install` helper for RISC-V kernel images and `System.map`.

Important symbols/configuration: chooses install basename `vmlinuz` for `Image.*`/`vmlinuz.efi`, else `vmlinux`; rotates existing files to `.old`; copies kernel image via `cat` and `System.map` via `cp`.

Dependencies/integration: invoked by generic install target with args `(version, image, System.map, install path)`.

Risks: unquoted `$4/$base-$1` and `$2`/`$3` are shell-fragile with spaces; intentionally simple and destructive only via rename/overwrite semantics.

Study notes: no bootloader integration here, just filesystem placement.
