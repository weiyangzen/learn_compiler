# Research: sources/bpf-next/sound/hda/codecs/side-codecs/hda_component.c

Source group: `group-004223-ba60dc729e71`
Grouped report: `Docs/researches/groups/group-004223-ba60dc729e71_research.md`

## `sources/bpf-next/sound/hda/codecs/side-codecs/hda_component.c`
Purpose: reusable HDA side-codec component-binding library coordinating codec master and up to four child side-codec devices.

Important symbols/configuration:
- `hda_component_acpi_device_notify()` forwards ACPI notify events to bound components that advertised `acpi_notify`.
- `hda_component_manager_bind_acpi_notifications()` installs one ACPI notify handler if any component wants notifications.
- `hda_component_manager_unbind_acpi_notifications()` removes that handler.
- `hda_component_manager_playback_hook()` fans out playback lifecycle actions in three ordered phases: `pre_playback_hook`, `playback_hook`, `post_playback_hook`.
- `struct hda_scodec_match` plus `hda_comp_match_dev_name()` implement relaxed device-name matching based on bus prefix, HID, and index.
- `hda_component_manager_init()` creates `component_match` entries for all expected child slots and registers the master via `component_master_add_with_match()`.
- `hda_component_manager_bind()` zeroes component slots then calls `component_bind_all()`.
- `hda_component_manager_free()` unregisters the master.

Dependencies/integration:
- Depends on Linux component framework, ACPI, HDA codec core, and `hda_component.h`.
- Used by vendor side-codec drivers like CS35L56/TAS2781 to bind per-amp child devices into one HDA codec instance.

Risks/study notes:
- Matching is string-based on `dev_name()`, not solely on device identity objects; understanding expected naming patterns is essential.
- Playback hook ordering is explicit and may matter for coordinated multi-amp behavior.
- `parent->comps[0].adev` is assumed as the ACPI handle source for notify registration.
