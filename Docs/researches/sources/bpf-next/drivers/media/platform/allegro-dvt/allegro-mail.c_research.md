# Research: sources/bpf-next/drivers/media/platform/allegro-dvt/allegro-mail.c

Source group: `group-002178-e6c32a8b4adf`
Grouped report: `Docs/researches/groups/group-002178-e6c32a8b4adf_research.md`

## `sources/bpf-next/drivers/media/platform/allegro-dvt/allegro-mail.c`
- Serializes and deserializes the private MCU mailbox protocol used by `allegro-core.c`.
- `msg_type_name()` maps enum values to readable names; it falls back to a static text buffer for unknown types.
- Core responsibilities are versioned encoders/decoders:
  - `allegro_encode_config_blob()` packs `create_channel_param` into firmware-specific word layouts.
  - `allegro_encode_mail()` wraps request bodies with the mailbox header.
  - `allegro_decode_mail()` parses firmware responses into uniform C structs.
- The file encodes a major protocol split between `MCU_MSG_VERSION_2018_2` and `MCU_MSG_VERSION_2019_2`; new firmware often switches from inline blobs to DMA-addressed blobs and reorders fields.
- Integration role: this is the ABI boundary between Linux-side structs and the opaque firmware message format.
- Risks:
  - `msg_type_name()` uses a shared static buffer for unknown values, so concurrent callers can race on the formatted fallback string.
  - `allegro_decode_mail()` does not discover protocol version from the message itself; callers must pre-seed `msg->header.version` correctly.
  - Many fields are named `unknown*` or are packed with magic bit positions, so maintenance requires protocol documentation or trace comparison.
