# Research: sources/bpf-next/sound/soc/codecs/cs35l56-shared.c

Source group: `group-004277-a20d43f73811`
Grouped report: `Docs/researches/groups/group-004277-a20d43f73811_research.md`

## `sources/bpf-next/sound/soc/codecs/cs35l56-shared.c`
- Purpose: shared CS35L56/CS35L63 support layer used by both ASoC and HDA-facing drivers. It centralizes regmap definitions, reset/hibernate flows, mailbox protocol, IRQ handling, DSP setup, calibration plumbing, speaker-ID GPIO helpers, and low-level hardware discovery.
- Important symbols/config: `cs35l56_set_asp_patch()` and `cs35l56_set_patch()` restore firmware-mutated registers; `cs35l56_regmap_*` / `cs35l63_regmap_*` encode bus endianness, register defaults, volatile/readable/precious rules, and `REGCACHE_MAPLE`; `cs35l56_fw_reg` tables abstract per-revision/per-device firmware register locations.
- Dependencies: heavy use of `regmap`, runtime PM, GPIO/regulator/SPI APIs, `cs_dsp`/`wmfw` firmware loader types, and `cs-amp-lib` for EFI calibration persistence and DSP coefficient helpers.
- Integration role: `cs35l56_hw_init()` identifies silicon, security state, OTP/firmware status, silicon UID, and default IRQ masks; runtime/system suspend-resume helpers preserve cache-only semantics around firmware hibernate/reset; `cs35l56_init_cs_dsp()` exposes Halo memory regions to higher-level DSP code in `cs35l56.c`.
- Risks: many sequences depend on strict ordering and bypassed regmap reads while cache-only is active; wrong `type`/`rev` selection changes firmware register addresses and reset sequences; SPI reset path assumes exclusive bus lock during reset; calibration path temporarily disables noise gates and depends on DSP control names/alg IDs matching firmware.
- Study notes: speaker-ID support has three tiers here: vendor/device property/GPIO in `cs35l56_get_speaker_id()`, on-chip GPIO validation/config/read helpers, and separate SoundWire XU parsing in `cs35l56.c`; exported symbols define the public “shared” ABI for transport-specific or higher-level codec drivers.
