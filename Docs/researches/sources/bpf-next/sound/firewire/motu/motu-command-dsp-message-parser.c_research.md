# Research: sources/bpf-next/sound/firewire/motu/motu-command-dsp-message-parser.c

Source group: `group-004216-85f3bfa0969a`
Grouped report: `Docs/researches/groups/group-004216-85f3bfa0969a_research.md`

## `sources/bpf-next/sound/firewire/motu/motu-command-dsp-message-parser.c`
- Purpose: Parses embedded command-DSP meter fragments carried inside MOTU isochronous data blocks.
- Important symbols/configuration: `struct msg_parser` maintains parser state, fragment interval, fragment accumulation, and the resulting `snd_firewire_motu_command_dsp_meter`. Initialization sets `interval` based on sample-frequency code because not every data block carries meaningful message bytes at higher rates.
- Dependencies/integration: Called from `amdtp-motu.c` RX payload processing when the device spec has `SND_MOTU_SPEC_COMMAND_DSP`. Exposes `copy_meter()` for hwdep ioctl retrieval.
- Risks: State-machine correctness depends on detecting `VALUES_AT_IMAGE_END` as an image delimiter. Parser runs under a spinlock and processes every data block, so malformed fragments can stall meter refresh until the next end marker.
- Study notes: The parser reconstructs 64-bit rolling values from 8-bit fragments, then keeps only upper 32-bit meter words.
