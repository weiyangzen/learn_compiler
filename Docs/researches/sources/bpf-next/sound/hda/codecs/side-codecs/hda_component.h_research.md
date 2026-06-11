# Research: sources/bpf-next/sound/hda/codecs/side-codecs/hda_component.h

Source group: `group-004223-ba60dc729e71`
Grouped report: `Docs/researches/groups/group-004223-ba60dc729e71_research.md`

## `sources/bpf-next/sound/hda/codecs/side-codecs/hda_component.h`
Purpose: public API and data structures for the HDA component-binding helper.

Important symbols/configuration:
- Limits: `HDA_MAX_COMPONENTS = 4`, `HDA_MAX_NAME_SIZE = 50`.
- `struct hda_component` stores bound device pointer, name, optional ACPI device and notification flags, and three playback hook stages plus ACPI notify callback.
- `struct hda_component_parent` holds the codec, a mutex, and the component slot array.
- Declares ACPI notification helpers, playback-hook fanout, init/bind/free helpers.
- Inline helpers:
  - `hda_component_from_index()` validates slot access.
  - `hda_component_manager_unbind()` wraps `component_unbind_all()` under the mutex.
- Provides no-op ACPI stubs when `CONFIG_ACPI` is disabled.

Dependencies/integration:
- Shared contract between HDA codec master drivers and side-codec component drivers.

Risks/study notes:
- Slot indexing is the central ABI between component parent and child drivers; many higher-level files compute amp index specifically to address this array.
