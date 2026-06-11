# Research: sources/bpf-next/include/sound/ump_convert.h

Source group: `group-003853-8615cd2f7b3d`
Grouped report: `Docs/researches/groups/group-003853-8615cd2f7b3d_research.md`

## `sources/bpf-next/include/sound/ump_convert.h`
Purpose: conversion context/API between legacy MIDI byte streams/control messages and UMP packets. Important structs are `ump_cvt_to_ump_bank` and `ump_cvt_to_ump`, plus convert/reset helpers; depends on `ump_msg.h`. Integration role: this is the stateful adapter that makes legacy rawmidi compatibility possible for UMP endpoints.
