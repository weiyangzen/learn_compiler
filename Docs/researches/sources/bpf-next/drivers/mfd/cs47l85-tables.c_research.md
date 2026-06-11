# Research: sources/bpf-next/drivers/mfd/cs47l85-tables.c

Source group: `group-002287-ef47f359f03f`
Grouped report: `Docs/researches/groups/group-002287-ef47f359f03f_research.md`

## `sources/bpf-next/drivers/mfd/cs47l85-tables.c`

Provides the same regmap-table role for the larger CS47L85 codec, but with revision-specific 16-bit and 32-bit patches, a much larger default table, more interfaces/blocks, and wider DSP memory coverage.

- Important symbols: `cs47l85_patch()` selects `reva` vs `revc` patch arrays based on `madera->rev`, then applies a 16-bit patch to `madera->regmap` and a 32-bit patch to `madera->regmap_32bit`. `cs47l85_is_adsp_memory()` enumerates many more DSP windows than CS47L35. The readable/volatile helpers expose a substantially larger feature set: extra FLLs, more inputs/outputs, AIF4, more DSPs, ASRC, ISRC, ANC/FCL/FCR coefficient regions, and 40 GPIOs.
- Configuration details: 16-bit configs are big-endian, `REGCACHE_MAPLE`, `max_register = 0x2fff`, with `cs47l85_reg_default` preloaded; SPI again adds `pad_bits = 16`. 32-bit configs use `reg_stride = 2`, `val_bits = 32`, and extend to `MADERA_DSP7_SCRATCH_2`. The 32-bit readable/volatile rules include `MADERA_WSEQ_SEQUENCE_1 ... 508`, OTP HPDET calibration, DSP1-7 config/scratch windows, and ADSP memory ranges.
- Dependencies: same Linux regmap/device/Madera headers as CS47L35, but this file also depends on a second regmap handle (`madera->regmap_32bit`) being available because its patch path always programs both 16-bit and 32-bit spaces.
- Integration role: this is the register-policy and silicon-fixup backend for CS47L85 support. The exported `regmap_config` objects and `cs47l85_patch()` let higher-level probe code instantiate correct bus regmaps, then apply revision-aware workarounds before normal codec or DSP control begins.
- Risks: revision handling is coarse: `rev` 0/1 share one patch set and all others fall into the `revc` path, so unsupported/newer revisions would silently reuse that branch. The file is large enough that manual maintenance errors are a real concern; visible comment inconsistencies include repeated/misaligned register labels and copied `R3088` comments across multiple DSP6 AUX entries. As with CS47L35, incorrect readable/volatile classification would break regcache correctness.
- Study notes: CS47L85 is best read as a superset of the CS47L35 pattern. Focus first on `cs47l85_patch()` for revision behavior, then on how the register taxonomy grows: more clock domains, more I/O paths, more DSP blocks, and dedicated ANC/ASRC coefficient/control areas. The contrast between the 16-bit control space and the 32-bit DSP/program space is central to understanding the file.
