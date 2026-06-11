# Research: sources/bpf-next/arch/riscv/boot/dts/allwinner/Makefile

Source group: `group-000855-c142b145cda8`
Grouped report: `Docs/researches/groups/group-000855-c142b145cda8_research.md`

## `sources/bpf-next/arch/riscv/boot/dts/allwinner/Makefile`
Purpose: lists Allwinner D1/D1s DTBs gated by `CONFIG_ARCH_SUNXI`.

Important symbols/configuration: multiple `sun20i-d1*` and `sun20i-d1s*` `.dtb` outputs.

Dependencies/integration: consumed by DT build system when `ARCH_SUNXI` is enabled.

Risks: purely declarative; naming/version suffixes like `v3.14` matter for exact board variants.

Study notes: indicates active supported boards but no binding logic itself.
