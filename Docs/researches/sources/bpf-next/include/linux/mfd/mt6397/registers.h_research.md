# Research: sources/bpf-next/include/linux/mfd/mt6397/registers.h

Source group: `group-003778-5b01db94337c`
Grouped report: `Docs/researches/groups/group-003778-5b01db94337c_research.md`

## `sources/bpf-next/include/linux/mfd/mt6397/registers.h`
Purpose: large register map for the MT6397 PMIC and related legacy blocks.

Important symbols/configuration: the file starts with top-level clock/reset/status/interrupt registers, then exposes efuse output windows, buck regulator blocks, digital and analog LDO blocks, speaker control, and audio codec/ADC/ZCD/NCP registers. Naming is mostly sequential `*_CON<n>` register series with 16-bit spacing.

Dependencies: downstream PMIC, audio, regulator, and other functional drivers use these offsets directly.

Integration role: hardware register ABI for the legacy MT6397 family. It is the address database backing the core and subsystem drivers.

Risks: the file provides addresses but almost no semantic field-level metadata, so consumers need separate knowledge for bit meanings. The sequential naming invites index-based mental models, but behavior is not encoded here. It is also easy to confuse top-level interrupt/status registers with per-block control windows because everything shares the `*_CON*` style.

Study notes: key regions are easy to spot by address bands: top/system around `0x0100`, efuse around `0x01c4`, bucks around `0x0200`, LDOs around `0x0400`, speaker around `0x0600`, and audio codec logic around `0x0700`.
