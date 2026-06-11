# Research: sources/bpf-next/include/sound/cs-amp-lib.h

Source group: `group-003849-07ee5c21b9c5`
Grouped report: `Docs/researches/groups/group-003849-07ee5c21b9c5_research.md`

## `sources/bpf-next/include/sound/cs-amp-lib.h`
Shared Cirrus smart-amp calibration support: packed EFI-stored calibration structs, DSP control-name mapping via `cirrus_amp_cal_controls`, firmware coefficient read/write APIs, EFI get/set helpers, vendor speaker-ID helpers, debugfs creation, and injectable test hooks. Dependencies are EFI, generic device types, and Cirrus DSP infrastructure; integration role is cross-driver calibration persistence and DSP programming, with risks around packed binary layout/ABI, EFI variable correctness, and name-based control lookup fragility.
