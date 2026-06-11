# Research: sources/bpf-next/arch/arm64/boot/install.sh

Source group: `group-000725-a5f350a3956c`
Grouped report: `Docs/researches/groups/group-000725-a5f350a3956c_research.md`

## `sources/bpf-next/arch/arm64/boot/install.sh`
Purpose: `make install` helper for arm64 kernels. It chooses an installed filename based on whether the image is compressed and rotates previous kernel/System.map files to `.old`.

Important symbols/configuration: arguments are kernel version, image path, System.map path, and install directory. If basename of `$2` is `Image.gz` or `vmlinuz.efi`, it installs as `vmlinuz-$version`; otherwise `vmlinux-$version`. It then overwrites via `cat $2 > ...` and copies `System.map`.

Dependencies/integration: pure POSIX shell plus `basename`, `mv`, `cat`, `cp`; invoked by the kernel build/install flow. Risks/study notes: variables are unquoted, so whitespace in paths would break; there is also no validation that `$4` exists. Behavior is intentionally simple and preserves only one `.old` generation.
