# Research: sources/bpf-next/drivers/soundwire/intel_ace2x.c

Source group: `group-003298-371fe6ed51af`
Grouped report: `Docs/researches/groups/group-003298-371fe6ed51af_research.md`

## `sources/bpf-next/drivers/soundwire/intel_ace2x.c`
- Purpose: Lunar Lake / ACE2x-specific Intel SoundWire ops. It replaces classic SHIM handling with HDaudio-EML helpers, adds BPT support, ACE2x-specific PDI discovery, and exports `sdw_intel_lnl_hw_ops`.
- Important symbols/config:
  - BPT path: `intel_ace2x_bpt_open_stream()`, `intel_ace2x_bpt_send_async()`, `intel_ace2x_bpt_wait()`, `intel_ace2x_bpt_close_stream()`.
  - Vendor SHIM init: `intel_shim_vs_init()` programs `ACTMCTL` fields from `bus->vendor_specific_prop`; `intel_shim_vs_set_clock_source()` updates `LVSCTL`.
  - Link PM/sync: `intel_link_power_up/down()`, `intel_sync_arm()`, `intel_sync_go[_unlocked]()`, `intel_check_cmdsync_unlocked()`.
  - DAI path resembles `intel.c` but skips direct SHIM/ALH register programming, relying on callbacks and HDaudio side effects.
  - Extra hooks: `intel_program_sdi()` and `intel_get_link_count()`.
- Dependencies/integration:
  - Heavy dependency on `sound/hda-mlink.h`, `sound/hda-sdw-bpt.h`, and `hdac_bus_eml_*` helpers.
  - Still uses Cadence/SoundWire core for stream graph management and PDI allocation.
- Risks:
  - BPT setup is intricate: DMA bandwidth, padding, fake frames for reads, and cleanup paths are easy to break.
  - `intel_prepare()` unconditionally calls `intel_params_stream()` even outside resume recovery, so DSP callback correctness matters.
  - `intel_pdi_init()` sets `pcm_out` from `SDW_SHIM2_PCMSCAP_ISS`; if intentional it is unusual, if not it is a likely bug hotspot.
- Study notes: compare this file against `intel.c` to see what changed in ACE2x: SHIM ownership moved to HDaudio EML, BPT was added, and PCM SHIM programming largely disappeared from the generic flow.
