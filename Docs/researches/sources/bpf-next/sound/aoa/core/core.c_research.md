# Research: sources/bpf-next/sound/aoa/core/core.c

Source group: `group-004205-6618e3b7a08a`
Grouped report: `Docs/researches/groups/group-004205-6618e3b7a08a_research.md`

## `sources/bpf-next/sound/aoa/core/core.c`
Implements AOA’s codec/fabric registry and single-active-fabric policy. Key symbols are global `fabric`, `codec_list`, `attach_codec_to_fabric`, `aoa_codec_register/unregister`, `aoa_fabric_register/unregister`, and `aoa_fabric_unlink_codec`. Dependencies are module refcounting, list management, and the ALSA helper layer; integration role is the control plane joining discovered codecs to the currently active fabric. Risks/study notes: module ownership/refcounting is central, fabric callbacks can fail partway through codec attachment, and the subsystem intentionally only supports one fabric/card at a time.
