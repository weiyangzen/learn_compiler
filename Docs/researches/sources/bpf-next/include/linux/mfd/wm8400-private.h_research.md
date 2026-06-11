# Research: sources/bpf-next/include/linux/mfd/wm8400-private.h

Source group: `group-003783-1e546778dc47`
Grouped report: `Docs/researches/groups/group-003783-1e546778dc47_research.md`

## `sources/bpf-next/include/linux/mfd/wm8400-private.h`
Purpose: WM8400 MFD-private core header defining the internal device struct plus the non-audio PMIC register map and bitfields.

Important symbols/configuration: `WM8400_REGISTER_COUNT` documents the register space size; `struct wm8400` owns `dev`, `regmap`, and six embedded `platform_device regulators[6]`. Register-address macros cover reset/ID, GPIO, power, regulators, DCDC, interrupt, shutdown, and line comparator blocks. Bitfield macros mirror the datasheet style used in `wm8400-audio.h`.

Dependencies: public `wm8400.h`, `mutex.h`, `platform_device.h`, `regmap.h`.

Integration role: central private ABI for the WM8400 MFD core and child drivers, especially regulator and GPIO/interrupt handling built on regmap.

Risks: like the audio header, it is macro-heavy and untyped; register programming errors will compile cleanly. Embedded `platform_device regulators[6]` ties child-device count to the public regulator IDs in `wm8400.h`, so mismatches would be structural. Several headers are included but not directly used in visible declarations, suggesting layering drift.

Study notes: this file splits cleanly into three concerns: core object (`struct wm8400`), register addresses, and field definitions. Read it together with `wm8400.h` to connect numeric regulator IDs to the child devices.
