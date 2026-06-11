# Research: sources/bpf-next/sound/isa/sb/sb_common.c

Source group: `group-004231-ecf267dd196c`
Grouped report: `Docs/researches/groups/group-004231-ecf267dd196c_research.md`

## `sources/bpf-next/sound/isa/sb/sb_common.c`
Purpose: shared Sound Blaster low-level DSP creation and primitive I/O helpers used across SB8/SB16-family drivers.

Important symbols/config:
- `snd_sbdsp_command()`, `snd_sbdsp_get_byte()`, and `snd_sbdsp_reset()` are the basic register-level primitives with busy-loop timeouts.
- `snd_sbdsp_probe()` identifies hardware generation from DSP version and sets `chip->hardware`, `chip->name`, `chip->version`.
- `snd_sbdsp_create()` allocates `struct snd_sb`, initializes locks, requests IRQ/DMA/IO resources, probes hardware, and returns the fully initialized chip object.

Dependencies/integration:
- All higher-level SB drivers rely on this file for lifecycle and DSP access.
- Exports mixer helpers implemented in `sb_mixer.c`, making this module the common ABI surface for the SB family.
- Handles special cases for `SB_HW_ALS4000`, `SB_HW_ALS100`, `SB_HW_CS5530`, `SB_HW_JAZZ16`.

Risks/study notes:
- DSP command/get-byte functions spin for up to `BUSY_LOOPS`; failures show as debug logs, so hangs may manifest as long stalls rather than explicit errors.
- Resource policy differs by hardware: ALS4000 skips standard IO resource allocation, and DMA16 is rejected unless it matches expected channel ranges.
- Hardware autodetection is version-major based; unsupported future/odd clones fall out as `-ENODEV`.
