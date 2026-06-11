# Research: sources/bpf-next/drivers/base/regmap/regmap-mmio.c

Source group: `group-001057-401261c34c18`
Grouped report: `Docs/researches/groups/group-001057-401261c34c18_research.md`

## `sources/bpf-next/drivers/base/regmap/regmap-mmio.c`
- Purpose/integration: provides MMIO regmap access with selectable 8/16/32-bit read/write functions, little/big-endian handling, optional relaxed MMIO or port-I/O access, no-increment block transfers, and optional clock gating around each access. `regmap_mmio_gen_context()` validates `regmap_config`, chooses the proper function pointers, and is used by `__regmap_init_mmio_clk()` / `__devm_regmap_init_mmio_clk()`; clock attachment can also be changed later via `regmap_mmio_attach_clk()` / `detach_clk()`.
- Risks/study notes: config validation is strict (`reg_bits` must be 8/16/32, no `pad_bits`, `reg_stride` must meet minimum stride, `use_relaxed_mmio` and `io_port` cannot both be set). Endian handling for no-increment transfers is partly emulated with `swab*_array()`, and clock lifetime is tricky because the context can own a looked-up clock or an externally attached one.
