# Research: sources/bpf-next/arch/mips/generic/board-boston.its.S

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/generic/board-boston.its.S`
Purpose: FIT image snippet for bundling the Boston board DTB. Key symbols/config: image `fdt-boston` includes `boot/dts/img/boston.dtb`; configuration `conf-boston` binds it to `kernel`. Integration: composed with generic `vmlinux.its.S` to generate multi-image FIT output. Study note: only DT inclusion/hash metadata lives here.
