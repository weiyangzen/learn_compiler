# Research: sources/bpf-next/sound/hda/codecs/side-codecs/cs35l56_hda.h

Source group: `group-004223-ba60dc729e71`
Grouped report: `Docs/researches/groups/group-004223-ba60dc729e71_research.md`

## `sources/bpf-next/sound/hda/codecs/side-codecs/cs35l56_hda.h`
Purpose: shared CS35L56 HDA state definition and exported probe/remove interface.

Important symbols/configuration:
- `struct cs35l56_hda` aggregates:
  - `struct cs35l56_base base`,
  - HDA codec pointer,
  - async `dsp_work`,
  - topology identity (`index`, `num_amps`, `system_name`, `amp_name`),
  - `struct cs_dsp`,
  - playback/suspend flags,
  - per-amp ALSA controls,
  - optional debugfs root.
- `cs35l56_hda_from_base()` is the standard container helper.
- Declares `cs35l56_hda_pm_ops`, `cs35l56_hda_common_probe()`, `cs35l56_hda_remove()`.

Dependencies/integration:
- Pulls in Cirrus DSP/firmware headers, GPIO, workqueue, regulators, and `sound/cs35l56.h`.
- Shared by transport-specific files.

Risks/study notes:
- `system_name` is `const char *` but may point to allocated memory later freed in remove; lifetime is controlled by implementation, not the type.
