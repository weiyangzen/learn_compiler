# Research: sources/bpf-next/sound/soc/intel/atom/sst/sst_loader.c

Source group: `group-004357-02f13584ea08`
Grouped report: `Docs/researches/groups/group-004357-02f13584ea08_research.md`

## `sources/bpf-next/sound/soc/intel/atom/sst/sst_loader.c`
- Purpose: Firmware acquisition, validation, parsing, memory copy scheduling, and DSP reset/start sequencing for SST firmware boot.
- Important symbols: `intel_sst_reset_dsp_mrfld()`, `sst_start_mrfld()`, `sst_validate_fw_image()`, `sst_parse_fw_memcpy()`, `sst_do_memcpy()`, `sst_firmware_load_cb()`, `sst_request_fw()`, `sst_load_fw()`.
- Dependencies: Uses firmware image structs from `sst.h`, memory-copy list nodes, PM QoS, and platform-specific post-download hook `sst_post_download_mrfld()`.
- Integration role: Transforms firmware blobs into a list of IRAM/DRAM/DDR copy operations, writes them into device memory, writes DCCM configuration, starts the DSP, and waits for firmware init completion via the IPC block mechanism.
- Risks: `sst_load_fw()` unconditionally sets `sst_state = SST_FW_RUNNING` at the end even if `ret_val` is nonzero; parsing trusts firmware-internal module/block counts after header validation; async firmware callback drops the image if state is no longer `SST_RESET` or cache already exists.
- Study notes: The firmware format here is custom, not ELF in the visible Baytrail path. The memcpy list abstraction keeps parsing separate from actual transfer and is also used for cleanup bookkeeping.
