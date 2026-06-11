# Research: sources/bpf-next/include/linux/greybus/interface.h

Source group: `group-003760-d2bbe930043e`
Grouped report: `Docs/researches/groups/group-003760-d2bbe930043e_research.md`

## `sources/bpf-next/include/linux/greybus/interface.h`
- Purpose: Greybus interface object definition and interface lifecycle API.
- Important symbols/config: `enum gb_interface_type`; quirk bits for missing features/legacy behavior/forced disable/no PM; `struct gb_interface` tracks control object, bundle list, manifest descriptors, IDs, feature flags, vendor/product identity, module/host links, quirks, state booleans, mutex, and mode-switch work/completion.
- Dependencies/integration: created per module interface, owns bundles and manifest parsing state, and cooperates with control/SVC for activation, enablement, mailbox events, and mode switching.
- Risks: many booleans (`disconnected`, `ejected`, `removed`, `active`, `enabled`, `mode_switch`, `dme_read`) imply nuanced state machine behavior not visible here.
- Study notes: quirks are a key compatibility mechanism for non-conforming or legacy Greybus firmware.
