# Research: sources/bpf-next/drivers/nvmem/apple-efuses.c

Source group: `group-002938-09f6b64b08d6`
Grouped report: `Docs/researches/groups/group-002938-09f6b64b08d6_research.md`

## `sources/bpf-next/drivers/nvmem/apple-efuses.c`
Purpose: simple read-only MMIO-backed Apple SoC eFuse provider.

Important symbols: `apple_efuses_read()` loops in 32-bit chunks with `readl_relaxed`; probe maps one resource, sets `add_legacy_fixed_of_cells = true`, `root_only = true`, and names the device `apple_efuses_nvmem`.

Dependencies/integration: integrates with DT-described fixed cells under the provider node via the legacy cell import path in `core.c`.

Risks/study notes: read helper only handles whole `u32` chunks; correctness relies on NVMEM core alignment/size rules. No explicit bounds checking beyond registered resource size.
