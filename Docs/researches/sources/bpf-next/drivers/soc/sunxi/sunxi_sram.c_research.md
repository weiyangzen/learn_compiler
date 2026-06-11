# Research: sources/bpf-next/drivers/soc/sunxi/sunxi_sram.c

Source group: `group-003294-d20f7a4b1493`
Grouped report: `Docs/researches/groups/group-003294-d20f7a4b1493_research.md`

## `sources/bpf-next/drivers/soc/sunxi/sunxi_sram.c`
- Purpose/integration: Allwinner SRAM controller driver plus exported claim/release API; parses DT SRAM section phandles, programs SRAM owner-selection bits, optionally exposes selected registers as syscon/regmap, and publishes debugfs state.
- Key details/risks: Main pieces are descriptor tables built with `SUNXI_SRAM_MAP/DATA`, `sunxi_sram_claim()/release()`, variant-specific regmap accessibility via `sunxi_sramc_variant`, and a singleton controller state (`sram_dev`, `base`, `sram_lock`). Risks include singleton/global design, direct register rewrites based on DT-provided function IDs, and possible debug/ownership confusion because `claimed` is software-only and not synchronized with external firmware or bootloader state.
