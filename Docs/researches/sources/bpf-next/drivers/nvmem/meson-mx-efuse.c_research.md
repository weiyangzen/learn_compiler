# Research: sources/bpf-next/drivers/nvmem/meson-mx-efuse.c

Source group: `group-002938-09f6b64b08d6`
Grouped report: `Docs/researches/groups/group-002938-09f6b64b08d6_research.md`

## `sources/bpf-next/drivers/nvmem/meson-mx-efuse.c`
Purpose: read-only Meson6/Meson8/Meson8b eFuse provider using direct controller programming.

Important symbols: `meson_mx_efuse_hw_enable()` powers up hardware and disables encryption, `meson_mx_efuse_read_addr()` performs one addressed read with polling, and `meson_mx_efuse_read()` iterates over `word_size`-sized elements. Match data changes both provider name and access granularity.

Dependencies/integration: MMIO + core clock-backed OF platform driver; imports legacy fixed OF cells.

Risks/study notes: hardware word size differs by SoC (`1` vs `4`), which affects address computation and consumer alignment expectations. Driver always exposes `SZ_512` bytes regardless of SoC variant.
