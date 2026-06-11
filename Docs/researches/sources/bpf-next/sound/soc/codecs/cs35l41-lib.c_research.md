# Research: sources/bpf-next/sound/soc/codecs/cs35l41-lib.c

Source group: `group-004276-2d43074356e6`
Grouped report: `Docs/researches/groups/group-004276-2d43074356e6_research.md`

## `sources/bpf-next/sound/soc/codecs/cs35l41-lib.c`
- Purpose: shared low-level support for CS35L41 transport drivers and codec logic. It centralizes regmap setup, OTP unpacking, errata patches, boost-mode sequencing, DSP mailbox helpers, GPIO config, and hibernate/restore flows.
- Important symbols/config:
  - `cs35l41_reg`, `cs35l41_regmap_i2c`, `cs35l41_regmap_spi`: default register state plus readable/volatile/precious policy for regcache/regmap.
  - `otp_map_1`, `otp_map_2`, `cs35l41_otp_map_map`, `cs35l41_otp_unpack()`: decode OTP bitfields into live trim/calibration registers.
  - `cs35l41_reva0_errata_patch`, `cs35l41_revb0_errata_patch`, `cs35l41_revb2_errata_patch`, `cs35l41_fs_errata_patch`: revision/sample-rate workarounds applied through regmap patch APIs.
  - `cs35l41_global_enable()`, `cs35l41_init_boost()`, `cs35l41_safe_reset()`: core power-state transitions for internal, external, and shared boost topologies.
  - `cs35l41_set_cspl_mbox_cmd()`: DSP mailbox command/ack loop with status validation.
- Dependencies: Linux `regmap`, `regulator`, `slab`; Cirrus DSP firmware support via `wmfw.h`; public chip definitions from `<sound/cs35l41.h>`. DSP-facing helpers assume `struct cs_dsp`/Halo firmware semantics.
- Integration role: exported symbols are the common ABI consumed by `cs35l41.c` and `cs35l41-spi.c` and likely any I2C binding outside this subset. This file is effectively the hardware policy layer beneath the ASoC component.
- Risks:
  - OTP unpacking depends on exact bit offsets and map IDs; wrong map selection or future silicon IDs fail with `-EINVAL`.
  - Several flows require TEST_KEY to be unlocked; misuse can silently break patching or power transitions.
  - Some `regmap_update_bits()` calls ignore return values (`cs35l41_set_channels()`, tail of `cs35l41_boost_config()`), so transport errors can be dropped.
  - Shared/external boost activation is timing-sensitive and coupled to IRQ `PLL_LOCK`.
- Study notes: trace the lifecycle `probe -> test_key_unlock -> errata -> otp_unpack -> gpio/boost init -> DSP init -> DAPM power events -> hibernate`. The boost-type switch statements are the main behavioral fork points.
