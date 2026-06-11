# Research: sources/bpf-next/drivers/staging/vc04_services/bcm2835-audio/vc_vchi_audioserv_defs.h

Source group: `group-003351-88a151c3b4ec`
Grouped report: `Docs/researches/groups/group-003351-88a151c3b4ec_research.md`

## `sources/bpf-next/drivers/staging/vc04_services/bcm2835-audio/vc_vchi_audioserv_defs.h`
- Purpose: wire-format definitions for host<->VideoCore audio service messaging.
- Important symbols/configuration: protocol versions `VC_AUDIOSERV_MIN_VER`/`VC_AUDIOSERV_VER`; write cookies; message type enum `vc_audio_msg_type`; payload structs for config/control/open/close/start/stop/write/result/complete; envelope `struct vc_audio_msg`.
- Dependencies: VCHIQ FourCC macro and kernel integer types; consumed by `bcm2835-vchiq.c`.
- Integration role: defines the firmware ABI the transport layer serializes onto VCHIQ.
- Risks: comments are repetitive and not very descriptive; protocol structs assume packed-compatible layout by convention but no explicit packing attributes are visible here; changing enum order would break compatibility.
- Study notes: `VC_AUDIO_MSG_TYPE_COMPLETE` plus write cookies is how the firmware reports bytes consumed back to ALSA.
