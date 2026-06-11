# Research: sources/bpf-next/sound/soc/intel/atom/sst-mfld-platform.h

Source group: `group-004357-02f13584ea08`
Grouped report: `Docs/researches/groups/group-004357-02f13584ea08_research.md`

## `sources/bpf-next/sound/soc/intel/atom/sst-mfld-platform.h`
- Purpose: Shared public header between the platform driver and the SST core wrapper layer.
- Important symbols: `struct pcm_stream_info`, `enum sst_drv_status`, `struct sst_compress_cb`, callback vtables `struct compress_sst_ops` and `struct sst_ops`, runtime wrapper `struct sst_runtime_stream`, device wrapper `struct sst_device`, and per-platform state `struct sst_data`.
- Configuration: Buffer sizing limits (`SST_MAX_BUFFER`, period bounds) and driver name `DRV_NAME`.
- Dependencies: Includes the DSP ABI header and control header, so it sits at the boundary between low-level firmware transport and ASoC platform code.
- Integration role: Defines the abstract operation surface that the SST core exports to the ALSA platform side. `sst_device` registration binds those ops to the global `sst` pointer used in platform/control files.
- Risks: The wrapper is intentionally thin; error handling and ownership largely live in callers. `struct sst_data` stores the reusable SSP command object and byte-stream buffer, so synchronization around `lock` matters.
- Study notes: This header is the contract between `sst_drv_interface.c` and the PCM/compress/control code. If tracing a call path, this is where function-pointer direction becomes clear.
