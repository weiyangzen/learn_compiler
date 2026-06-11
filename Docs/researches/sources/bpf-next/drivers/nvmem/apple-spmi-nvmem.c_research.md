# Research: sources/bpf-next/drivers/nvmem/apple-spmi-nvmem.c

Source group: `group-002938-09f6b64b08d6`
Grouped report: `Docs/researches/groups/group-002938-09f6b64b08d6_research.md`

## `sources/bpf-next/drivers/nvmem/apple-spmi-nvmem.c`
Purpose: exposes a 64KB SPMI address space as byte-addressable NVMEM on Apple PMICs.

Important symbols: static `apple_spmi_regmap_config` sets 16-bit register addresses and 8-bit values; probe uses `devm_regmap_init_spmi_ext()`, then wires `regmap_bulk_read`/`regmap_bulk_write` directly into `nvmem_config`.

Dependencies/integration: requires SPMI plus regmap support; it is a read-write provider named `spmi_nvmem`.

Risks/study notes: `reg_read`/`reg_write` are cast function pointers to regmap helpers, so ABI expectations must match `nvmem_reg_*_t`. Size is fixed to `0xffff`, exposing the whole extended register range whether or not all offsets are meaningful.
