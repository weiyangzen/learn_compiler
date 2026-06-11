# Research: sources/bpf-next/sound/pci/echoaudio/echoaudio_dsp.h

Source group: `group-004244-f8a4a3cfe356`
Grouped report: `Docs/researches/groups/group-004244-f8a4a3cfe356_research.md`

## `sources/bpf-next/sound/pci/echoaudio/echoaudio_dsp.h`
- Shared ABI/config header for Echo DSP communication. It defines family-specific timeouts/features, DSP register offsets/bits, vector/slave commands, clock/control constants, audio format codes, SG entry layout, and the exact `struct comm_page` shared with firmware.
- Important symbols: family selectors (`ECHOGALS_FAMILY`, `ECHO24_FAMILY`, `ECHO3G_FAMILY`, `INDIGO_FAMILY`), register offsets `CHI32_*`, status bits `CHI32_STATUS_*`, vector commands `DSP_VC_*`, audio formats `DSP_AUDIOFORM_*`, control-register bits `GML_*`, `E3G_*`, `MIA_*`, `INDIGO_EXPRESS_*`, and `struct comm_page`.
- Dependencies: compile-time card-family macros must be defined before inclusion; little-endian kernel types are used throughout because DSP-visible memory is LE.
- Integration role: this is the contract between host driver code and DSP firmware. Card-specific DSP files mostly manipulate fields and bitmasks defined here.
- Risks: comments explicitly say `struct comm_page` must not change; field offsets are firmware ABI. Super-interleave encodings and family-specific vector values are easy places for silent incompatibility if a card macro is wrong.
- Study notes: start with `struct comm_page`; almost every runtime path in the Echo driver writes fields here, waits for `handshake`, then issues a `DSP_VC_*` command.
