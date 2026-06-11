# Research: sources/bpf-next/arch/parisc/install.sh

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/install.sh`
Purpose: `make install` helper for PA-RISC kernels.

Important symbols/configuration:
- Chooses install basename `vmlinuz` vs `vmlinux` by source filename.
- Rotates previous kernel/System.map to `.old`.
- Writes kernel via `cat` and map via `cp`.

Dependencies/integration:
- Shell-side deployment helper; no build logic beyond file naming.

Risks/study notes:
- Unquoted positional parameters make whitespace in paths unsafe.
- No bootloader update logic; only copies files.
