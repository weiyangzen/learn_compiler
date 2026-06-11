# Research: sources/bpf-next/drivers/base/regmap/regmap-sdw.c

Source group: `group-001057-401261c34c18`
Grouped report: `Docs/researches/groups/group-001057-401261c34c18_research.md`

## `sources/bpf-next/drivers/base/regmap/regmap-sdw.c`
- Purpose/integration: base SoundWire backend mapping regmap bulk reads/writes onto `sdw_nread_no_pm()` / `sdw_nwrite_no_pm()` with 32-bit little-endian register addresses embedded in the first 4 bytes of the formatted buffer. `regmap_sdw_config_check()` enforces 32-bit registers, zero `pad_bits`, and no multi-register write mode before core init.
- Risks/study notes: this backend is raw-transfer oriented; it does not expose per-register `reg_read`/`reg_write`, so callers rely on core buffer formatting matching SoundWire expectations. The config restriction against `can_multi_write` is important because this transport only understands contiguous bulk semantics.
