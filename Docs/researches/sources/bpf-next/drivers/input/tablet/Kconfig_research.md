# Research: sources/bpf-next/drivers/input/tablet/Kconfig

Source group: `group-002031-1c533eed2a2e`
Grouped report: `Docs/researches/groups/group-002031-1c533eed2a2e_research.md`

## `sources/bpf-next/drivers/input/tablet/Kconfig`
- Purpose: Kconfig menu for tablet-class input drivers in this subset.
- Important symbols/config: top-level `INPUT_TABLET`; per-driver toggles such as `TABLET_USB_ACECAD`, `TABLET_USB_AIPTEK`, `TABLET_USB_HANWANG`, `TABLET_USB_KBTAB`, `TABLET_USB_PEGASUS`, and `TABLET_SERIAL_WACOM4`.
- Dependencies/integration: USB drivers depend on `USB_ARCH_HAS_HCD` and `select USB`; the serial Wacom driver `select SERIO`; help text documents resulting module names.
- Risks/study notes: this file is purely build-time wiring; the serial tablet option is the only one here that pulls in the serio stack directly.
