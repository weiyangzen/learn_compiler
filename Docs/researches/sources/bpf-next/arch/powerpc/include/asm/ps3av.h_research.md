# Research: sources/bpf-next/arch/powerpc/include/asm/ps3av.h

Source group: `group-000815-9a6350878ba7`
Grouped report: `Docs/researches/groups/group-000815-9a6350878ba7_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/ps3av.h`
Purpose: protocol definitions for the PS3 AV backend command interface and higher-level AV mode-setting helpers.

Important symbols/configuration: extensive command IDs (`PS3AV_CID_*`), mode/port/color/audio constants, packet header structs (`ps3av_send_hdr`, `ps3av_reply_hdr`), command payload structs for monitor info, video/audio mode, mute, HDMI mode, and batched `ps3av_pkt_avb_param`.

Dependencies: PS3 transport layer implementation elsewhere; packet layout is ABI-sensitive and includes packed structures.

Integration role: defines the wire-format contract used by PS3 AV driver code to talk to backend firmware/system controller.

Risks: many fixed-width fields and packed layouts must match firmware exactly; `get_status(buf)` assumes a `u32`-indexed buffer layout; a mix of `u16`, `u32`, and bitfields makes host-endianness/layout review important.

Study notes: the header provides both low-level packet builders/senders (`ps3av_do_pkt`) and higher-level mode helpers (`ps3av_set_video_mode`, `ps3av_get_auto_mode`); `PS3AV_PKT_AVB_PARAM_MAX_BUF_SIZE` statically sizes a multiplexed payload area.
