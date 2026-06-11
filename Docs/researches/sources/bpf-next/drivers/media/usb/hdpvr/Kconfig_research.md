# Research: sources/bpf-next/drivers/media/usb/hdpvr/Kconfig

Source group: `group-002265-829c31fbadc4`
Grouped report: `Docs/researches/groups/group-002265-829c31fbadc4_research.md`

## `sources/bpf-next/drivers/media/usb/hdpvr/Kconfig`
**Purpose:** Kconfig entry for the Hauppauge HD PVR USB V4L2 driver. **Key symbols/config:** `VIDEO_HDPVR`, `tristate`, `depends on VIDEO_DEV`. **Deps/integration:** enables building the `hdpvr` module when V4L2 core is present. **Risks:** no optional selects here, so all deeper feature wiring is handled in code or other Kconfig areas. **Study notes:** this is the top-level build gate for the HD PVR subtree.
