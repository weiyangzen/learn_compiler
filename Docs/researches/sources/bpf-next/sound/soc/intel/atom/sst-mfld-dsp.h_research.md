# Research: sources/bpf-next/sound/soc/intel/atom/sst-mfld-dsp.h

Source group: `group-004357-02f13584ea08`
Grouped report: `Docs/researches/groups/group-004357-02f13584ea08_research.md`

## `sources/bpf-next/sound/soc/intel/atom/sst-mfld-dsp.h`
- Purpose: Firmware/DSP interface header for Merrifield/Baytrail-class SST devices. It defines IPC IDs, mailbox sizes, stream parameter structs, firmware reply structs, timestamp layouts, and generic byte-stream container `snd_sst_bytes_v2`.
- Important symbols: `SST_MAX_BIN_BYTES`, mailbox offsets, IPC command IDs like `IPC_IA_ALLOC_STREAM_MRFLD`, `IPC_IA_START_STREAM_MRFLD`, `IPC_IA_DRAIN_STREAM_MRFLD`; stream/config structs `snd_sst_params`, `snd_sst_alloc_mrfld`, `snd_sst_tstamp`, and IPC headers `ipc_header_mrfld`, `ipc_dsp_hdr`.
- Dependencies: Used by both the platform-facing SST wrapper (`sst-mfld-platform*`) and the core SST transport/firmware code. Struct packing and bitfields are critical because these layouts are written directly to device memory or mailbox regions.
- Integration role: Defines the on-wire/on-mailbox ABI used by PCM/compress allocation, control byte streams, timestamps, firmware init replies, and stream lifecycle IPC.
- Risks: Bitfields in packed structs are compiler/endianness sensitive; correctness depends on kernel conventions and platform expectations. Several constants overlap semantically across old/new IPC styles, so readers need to track which code path uses which header flavor.
- Study notes: For stream allocation and control flow, the key structs are `snd_sst_params`, `snd_sst_alloc_mrfld`, `snd_sst_tstamp`, and `snd_sst_bytes_v2`. Keep this header nearby when reading `sst_stream.c`, `sst_drv_interface.c`, and `sst-atom-controls.c`.
