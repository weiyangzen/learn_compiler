# Research: sources/bpf-next/drivers/media/i2c/sony-btf-mpx.c

Source group: `group-002150-7960fb47cc5b`
Grouped report: `Docs/researches/groups/group-002150-7960fb47cc5b_research.md`

## `sources/bpf-next/drivers/media/i2c/sony-btf-mpx.c`
Purpose: Audio multiplex (MPX) companion driver for Sony BTF tuner modules. It configures TV audio demod/matrix settings for mono, A2, NICAM, bilingual modes, and region-specific standards.

Important symbols/configuration: `struct sony_btf_mpx` stores selected MPX preset index and requested V4L2 tuner audio mode. `mpx_audio_modes[]` is the core table: each entry describes register values for modus, source, prescalers, system, and volume for a regional audio standard. `mpx_setup()` resets the MPX block, derives the correct `SOURCE` field from requested audmode, then writes the full register sequence using `mpx_write()`. `sony_btf_mpx_s_std()` maps V4L2 video standard to a default MPX mode base index.

Dependencies/integration: Pure V4L2 subdev tuner/video ops; it relies on the surrounding tuner stack to call `s_std` and `s_tuner`. Uses raw `i2c_transfer()` with a 5-byte command format rather than SMBus helpers.

Risks/study notes: `force_mpx_mode` is declared as a module parameter but never used in visible code. The mode table is hardware-specific to the BTF-PG472Z comments and assumes detailed register semantics that are not abstracted elsewhere. Good study target for how analog audio standard selection was historically bolted onto tuner subsystems.
