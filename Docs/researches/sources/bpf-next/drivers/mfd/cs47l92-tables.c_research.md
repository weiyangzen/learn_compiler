# Research: sources/bpf-next/drivers/mfd/cs47l92-tables.c

Source group: `group-002288-971aa0a8f785`
Grouped report: `Docs/researches/groups/group-002288-971aa0a8f785_research.md`

## `sources/bpf-next/drivers/mfd/cs47l92-tables.c`
Purpose: equivalent regmap/patch table file for CS47L92, with both 16-bit and 32-bit revision-A patches and narrower hardware capability than CS47L90.

Important symbols/configuration:
- `cs47l92_reva_16_patch[]` and `cs47l92_reva_32_patch[]`: paired patch sequences; `cs47l92_patch()` applies both, first to `madera->regmap`, then to `madera->regmap_32bit`.
- `cs47l92_reg_default[]`: reset/cache defaults for the CS47L92 register set. Compared with CS47L90, this part exposes fewer GPIOs, fewer DSP/ASRC/ISRC resources, and different FLL register layouts/defaults.
- `cs47l92_is_adsp_memory()`: only four DSP memory windows are exposed.
- `cs47l92_16bit_readable_register()` / `_volatile_register()`: readable and volatile policies using many range cases and some CS47L92-specific constants such as `CS47L92_FLL1_CONTROL_7`, `CS47L92_AIF3TX5MIX_*`.
- `cs47l92_32bit_readable_register()` / `_volatile_register()`: only write sequencer, OTP HPDET calibration, `DSP1` config/error block, and ADSP memory are readable/volatile.
- Exported regmaps mirror the CS47L90 structure; SPI uses `pad_bits = 16`, 32-bit maps use `reg_stride = 2`, all big-endian, all `REGCACHE_MAPLE`.

Dependencies/integration:
- Same core dependencies as CS47L90: regmap, device/module, Madera register headers, and local `"madera.h"`.
- Integrates with a `struct madera` instance that must provide both 16-bit and 32-bit regmaps, since probe patching requires both.

Risks:
- Patch application is split across two regmaps; failure after the 16-bit patch leaves partial device state.
- The large whitelist is again hand-maintained; this part’s use of both generic `MADERA_*` and chip-specific `CS47L92_*` constants increases maintenance burden.
- IRQ mask defaults are not all fully masked like CS47L90; behavior depends more on the encoded default mask policy in the table.
- 32-bit support is limited to one DSP block plus ADSP memory windows, so callers must not assume CS47L90-like breadth.

Study notes:
- The useful comparison is against `cs47l90-tables.c`: CS47L92 is a smaller derivative with more targeted 32-bit access.
- The two-stage patching path is the biggest behavioral difference.
- The regmap callbacks encode the hardware feature matrix more clearly than the default table alone.
