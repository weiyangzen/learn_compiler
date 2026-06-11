# Research: sources/bpf-next/drivers/nvmem/uniphier-efuse.c

Source group: `group-002939-02b4062927b4`
Grouped report: `Docs/researches/groups/group-002939-02b4062927b4_research.md`

## `sources/bpf-next/drivers/nvmem/uniphier-efuse.c`
Very small UniPhier read-only eFuse provider: map one MMIO resource, read bytes with `readb()`, register NVMEM. Important symbols are just `uniphier_efuse_priv`, `uniphier_reg_read()`, and the standard `nvmem_config` fields (`stride = 1`, `word_size = 1`, `add_legacy_fixed_of_cells = true`). Risk surface is low; all bounds and policy are delegated to the NVMEM core and DT sizing.
