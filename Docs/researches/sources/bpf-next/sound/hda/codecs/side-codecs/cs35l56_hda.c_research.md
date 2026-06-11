# Research: sources/bpf-next/sound/hda/codecs/side-codecs/cs35l56_hda.c

Source group: `group-004223-ba60dc729e71`
Grouped report: `Docs/researches/groups/group-004223-ba60dc729e71_research.md`

## `sources/bpf-next/sound/hda/codecs/side-codecs/cs35l56_hda.c`
Purpose: main CS35L56 HDA side-codec implementation: firmware loading, mixer/control creation, HDA component binding, playback hooks, runtime/system PM, ACPI parsing, and platform quirks.

Important symbols/configuration:
- `cs35l56_hda_dai_config[]` programs ASP1 format/slot routing and disables Windows-carried mixer state.
- Playback path:
  - `cs35l56_hda_play()` waits for DSP work, runtime-resumes, sends `CS35L56_MBOX_CMD_AUDIO_PLAY`, waits for PS0, enables ASP RX/TX bits.
  - `cs35l56_hda_pause()` clears playback, sends pause mailbox, disables ASP lanes, releases runtime PM.
  - `cs35l56_hda_playback_hook()` maps HDA PCM actions to play/pause, with special suspended-state handling.
- Runtime PM:
  - `cs35l56_hda_runtime_suspend()` stops DSP if booted, then calls shared suspend.
  - `cs35l56_hda_runtime_resume()` resumes shared state, restarts DSP if needed, otherwise forces hibernate state on failure.
- ALSA controls:
  - posture control via `posture_number`,
  - four ASP TX source enumerations driven by `cs35l56_tx_input_*`,
  - signed speaker playback volume with TLV dB scale.
  - `cs35l56_hda_create_controls()` dynamically prefixes controls with `amp_name`.
- Firmware workflow:
  - `cs35l56_hda_request_firmware_file()` normalizes filenames to lowercase with non-alnum replacement.
  - `cs35l56_hda_request_firmware_files()` implements fallback order across `(system, amp)` specific and generic `.wmfw`/`.bin`.
  - `cs35l56_hda_fw_load()` powers the DSP down/up, selects firmware based on preloaded ROM/runtime version, applies calibration, reinitializes audio, and logs tuning.
  - Firmware loading runs asynchronously in `dsp_work`.
- Debugfs calibration wrappers expose calibration operations while acquiring runtime PM.
- Component binding:
  - `cs35l56_hda_bind()` attaches the amp to a slot in `hda_component_parent`, installs playback hook, queues DSP work, creates controls/debugfs.
  - `cs35l56_hda_unbind()` cancels DSP work, removes controls/debugfs, powers DSP down if patched, clears component slot.
- System PM:
  - suspend disables shared IRQ before `no_irq`, pauses playback, and later asserts shared reset.
  - resume sequences re-disable IRQ during early phases, generate a spec-compliant reset pulse, runtime-resume, optionally reload firmware, and resume playback.
- Platform quirk:
  - `cs35l56_hda_fixup_yoga9()` repairs wrong `cirrus,dev-index` values for subsystem `17AA390B`.
- ACPI parsing:
  - `cs35l56_hda_read_acpi()` resolves ACPI companion even for serial-multi-instantiate, applies fixups, reads `cirrus,dev-index`, derives `system_name`, speaker ID suffix, and reset GPIO.
- Entry/exit:
  - `cs35l56_hda_common_probe()` performs reset, hw init, initial firmware boot, DSP halo init, DAI programming, runtime PM setup, and component registration.
  - `cs35l56_hda_remove()` unregisters component, tears down PM/DSP state, frees `system_name`, asserts reset.
  - Exports `cs35l56_hda_common_probe`, `cs35l56_hda_remove`, `cs35l56_hda_pm_ops`.

Dependencies/integration:
- Heavy dependence on shared Cirrus support libraries: `cs35l56_base`, DSP firmware APIs, amp calibration library, regmap, HDA component library, and generic HDA hooks.
- This is the core implementation used by both I2C and SPI transport wrappers.

Risks/study notes:
- Many control paths wait on `dsp_work`; async firmware load ordering matters for correct mixer/register access.
- `system_name` ownership is subtle: it may come from ACPI directly or from `kasprintf()` with a speaker-ID suffix; cleanup is manual.
- Control creation uses stack `name` buffers passed into `snd_ctl_new1()`, which is safe only if ALSA copies names internally.
- Firmware behavior differs depending on whether BIOS already patched firmware; study `firmware_missing` and `preloaded_fw_ver` branches carefully.
- IRQ sharing and reset sharing are first-class constraints; suspend/resume sequencing is designed around those races.
