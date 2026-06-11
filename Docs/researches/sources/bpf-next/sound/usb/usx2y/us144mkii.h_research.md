# Research: sources/bpf-next/sound/usb/usx2y/us144mkii.h

Source group: `group-004411-80121bb38245`
Grouped report: `Docs/researches/groups/group-004411-80121bb38245_research.md`

## `sources/bpf-next/sound/usb/usx2y/us144mkii.h`
- Purpose: central ABI/header for the new US-144MKII driver family.
- Important symbols/configuration: USB IDs/endpoints, vendor/class request codes, URB counts/sizes, audio format constants (`NUM_CHANNELS=4`, `BYTES_PER_SAMPLE=3`), capture decode geometry, and the large `struct tascam_card` state container.
- Dependencies/integration: includes ALSA core/PCM/rawmidi headers and `us144mkii_pcm.h`; function prototypes expose URB management, MIDI callbacks, control creation, and PCM operations to sibling compilation units.
- Risks/study notes: `struct tascam_card` is the shared contract across all files, so field semantics such as `active_urbs`, routing selectors, feedback pattern indices, and work items are the main study anchor; many fields are mutated across IRQ/workqueue/process contexts, so lock/atomic expectations here matter more than comments.
