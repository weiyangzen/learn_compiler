# Research: sources/bpf-next/drivers/hid/intel-ish-hid/Makefile

Source group: `group-001869-2fc327d68c81`
Grouped report: `Docs/researches/groups/group-001869-2fc327d68c81_research.md`

## `sources/bpf-next/drivers/hid/intel-ish-hid/Makefile`
- Purpose: object composition for the Intel ISH HID stack.
- Important symbols/config: builds three main modules under `CONFIG_INTEL_ISH_HID` (`intel-ishtp`, `intel-ish-ipc`, `intel-ishtp-hid`) and one extra under `CONFIG_INTEL_ISH_FIRMWARE_DOWNLOADER` (`intel-ishtp-loader`).
- Integration role: shows subsystem layering: generic ISHTP core in `ishtp/`, hardware IPC in `ipc/`, HID bridge in top-level sources, optional loader client separately.
- Dependencies: `ccflags-y += -I $(src)/ishtp` exposes internal transport headers broadly.
- Risks: internal include-path injection suggests tight coupling and weaker module encapsulation.
- Study notes: this file is the quickest map of which translation units implement transport vs PCI/IPC vs HID/client logic.
