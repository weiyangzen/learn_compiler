# Research: sources/bpf-next/sound/soc/intel/catpt/messages.h

Source group: `group-004362-6518db59c98f`
Grouped report: `Docs/researches/groups/group-004362-6518db59c98f_research.md`

## `sources/bpf-next/sound/soc/intel/catpt/messages.h`
Protocol header for the CATPT firmware ABI: reply codes, global/stream/notify message bitfields, audio/ring/module/memory structures, Dx save metadata, and firmware-ready/notification payload layouts. This file is the canonical dependency for IPC marshalling and response decoding; study `union catpt_global_msg`, `union catpt_stream_msg`, `union catpt_notify_msg`, module IDs, and `catpt_dx_context`, with the main risk being packed bitfield layout tight-coupling to the expected compiler/endianness contract.
