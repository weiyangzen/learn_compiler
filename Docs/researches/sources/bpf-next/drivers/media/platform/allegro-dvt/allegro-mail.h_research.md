# Research: sources/bpf-next/drivers/media/platform/allegro-dvt/allegro-mail.h

Source group: `group-002178-e6c32a8b4adf`
Grouped report: `Docs/researches/groups/group-002178-e6c32a8b4adf_research.md`

## `sources/bpf-next/drivers/media/platform/allegro-dvt/allegro-mail.h`
- Declares the private mailbox ABI: message types, firmware versions, request/response structs, config blob struct, and encode/decode APIs.
- `struct create_channel_param` is the densest contract; it collects codec, rate control, GOP, CU/TU, filter, and LDA settings that `allegro-mail.c` later bit-packs.
- `struct mcu_msg_encode_frame_response` is especially important because `allegro-core.c` consumes its partition offsets, tile geometry, slice type, QP, and error code to finalize buffers.
- Integration role: shared contract between the driver core and mailbox codec.
- Study note: the header exposes which fields are true firmware ABI versus Linux-local policy; many enums and bit flags are firmware-specific rather than V4L2-native.
