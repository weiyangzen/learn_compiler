# Research: sources/bpf-next/drivers/ps3/ps3av_cmd.c

Source group: `group-003113-d4e34b6b902b`
Grouped report: `Docs/researches/groups/group-003113-d4e34b6b902b_research.md`

## `sources/bpf-next/drivers/ps3/ps3av_cmd.c`
Purpose: packet-construction and command wrapper layer for PS3 AV operations, translating generic mode/audio settings into firmware packet formats sent through `ps3av_do_pkt()`.

Important symbols/configuration: conversion tables `ps3av_video_fmt_table[]`, `ps3av_cs_video2av_table[]`, and `ps3av_vid_video2av_table[]`; command entry points like `ps3av_cmd_init()`, `ps3av_cmd_avb_param()`, `ps3av_cmd_audio_mode()`; helpers that fill packet blobs for batch AVB sends.

Dependencies: depends on `ps3av.c` exports (`ps3av_do_pkt()`, `ps3av_set_hdr()`, `ps3av_video_mode2res()`), PS3 AV packet/status definitions from `asm/ps3av.h`, and `ps3_gpu_mutex` from `asm/ps3gpu.h` to serialize AVB programming with GPU-related operations.

Integration role: bridges policy from `ps3av.c` to firmware ABI; batch packet builders are consumed during video/audio mode programming, while simple wrappers expose one-command transactions for init, mute, monitor info, HDMI mode, and hardware config.

Risks: `ps3av_cnv_ns()` appears to index `ps3av_ns_table` with `PS3AV_CMD_AUDIO_FS_44K - BASE` instead of `fs - BASE`, which would always select the first row and looks like a real bug in N/CTS calculation; several helpers silently fall back to defaults after logging, which can mask invalid caller values.

Study notes: distinguish packet builders returning byte lengths (`ps3av_cmd_set_*`) from command senders returning status. `ps3av_cmd_set_audio_mode()` is the main place where channel layout, source, and IEC channel-status bits are derived.
