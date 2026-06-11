# Research: sources/bpf-next/include/media/tuner.h

Source group: `group-003827-f3ba2419a048`
Grouped report: `Docs/researches/groups/group-003827-f3ba2419a048_research.md`

## `sources/bpf-next/include/media/tuner.h`
Purpose: legacy tuner identifier namespace and setup contract. It contains many `TUNER_*` numeric IDs, TDA9887-related config flags/macros, `enum tuner_mode`, and `struct tuner_setup` for broadcasting tuner configuration to multiple devices.  
Dependencies/integration: kernel-only header tied to V4L2 tuner modes and media-controller support. Risk/study note: large flat ID space is effectively ABI within the media stack, and comments show the API evolved to support multiple tuner devices with mode masking.
