# Research: sources/bpf-next/drivers/platform/raspberrypi/vchiq-mmal/mmal-msg.h

Source group: `group-003076-9c36fd77d95d`
Grouped report: `Docs/researches/groups/group-003076-9c36fd77d95d_research.md`

## `sources/bpf-next/drivers/platform/raspberrypi/vchiq-mmal/mmal-msg.h`
- Purpose: wire-format contract for MMAL messages exchanged over VCHIQ between the host driver and VideoCore firmware.
- Important symbols: `VC_MMAL_VER`/`VC_MMAL_MIN_VER`, `MMAL_MSG_MAX_SIZE`/`MMAL_MSG_MAX_PAYLOAD`, `enum mmal_msg_type`, `enum mmal_msg_port_action_type`, buffer flags such as `MMAL_BUFFER_HEADER_FLAG_EOS`, and the top-level `struct mmal_msg`.
- Layout-critical structs: `mmal_msg_header`, component/port request-reply structs, `mmal_msg_buffer_from_host`, and parameter/event payload structs. The header comments explicitly warn that protocol layout assumes 32-bit pointers and no padding.
- Dependencies: pulls in `mmal-msg-common.h`, `mmal-msg-format.h`, `mmal-msg-port.h`, and `mmal-vchiq.h`; embedded members such as `struct mmal_port`, `struct mmal_es_format`, and `union mmal_es_specific_format` tie it to the rest of the MMAL type system.
- Integration role: `mmal-vchiq.c` builds and decodes these structs directly, and `vchiq_mmal_init()` later enforces ABI size assumptions with `BUILD_BUG_ON()`.
- Risks/study notes: protocol safety depends on struct packing and fixed-width types; reply structs duplicate `status` both in message header and payload; `payload[MMAL_MSG_MAX_PAYLOAD]` provides a raw fallback but can hide type/size mismatches.
