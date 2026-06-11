# Research: sources/bpf-next/arch/arm64/boot/dts/allwinner/Makefile

Source group: `group-000720-63584f75711c`
Grouped report: `Docs/researches/groups/group-000720-63584f75711c_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/allwinner/Makefile`
Purpose: large Allwinner DTB manifest under `CONFIG_ARCH_SUNXI`. It enumerates many board-specific `sun50i`/`sun55i` variants and drives which blobs appear in the boot artifacts; risks are maintenance churn, filename drift, and lack of per-target flags or overlay composition despite a wide board matrix.
