# Research: sources/bpf-next/arch/powerpc/boot/install.sh

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/install.sh`
Purpose: `make install` helper script for PPC boot images. Key behavior: renames existing installed image/System.map to `.old`, copies new image and map, warns if `INSTALLKERNEL` is unavailable. Dependencies: shell utilities `basename`, `mv`, `cp`, `cat`. Role: deployment convenience, not runtime logic. Risks/study: blindly writes to `$4`; no fsync/signing/bootloader integration.
