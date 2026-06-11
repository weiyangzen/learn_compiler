# Research: sources/bpf-next/arch/arm/boot/install.sh

Source group: `group-000691-17593253fe06`
Grouped report: `Docs/researches/groups/group-000691-17593253fe06_research.md`

## `sources/bpf-next/arch/arm/boot/install.sh`
Purpose: `make install` helper for ARM kernels that copies the built image and `System.map` into an install directory.

Important symbols/configuration: Selects `base=vmlinuz` when `$2` basename is `zImage`, otherwise `vmlinux`; rotates existing installs to `.old`; optionally runs `/sbin/loadmap`.

Dependencies/integration: Invoked by kernel install targets with positional args `(version, image, map, path)`.

Risks/study notes: Shell variables are unquoted, so spaces in paths would break. It overwrites by `cat $2 > $4/$base-$1`; simple but assumes local filesystem semantics and existing destination directory.
