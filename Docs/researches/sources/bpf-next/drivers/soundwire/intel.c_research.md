# Research: sources/bpf-next/drivers/soundwire/intel.c

Source group: `group-003298-371fe6ed51af`
Grouped report: `Docs/researches/groups/group-003298-371fe6ed51af_research.md`

## `sources/bpf-next/drivers/soundwire/intel.c`
- Purpose: baseline Intel SoundWire master implementation for older SHIM/ALH generations. It handles link power, SHIM register sequencing, PDI/ALH programming, ASoC DAI lifecycle, and debugfs exposure, then exports `sdw_intel_cnl_hw_ops`.
- Important symbols/config:
  - Register wait helpers: `intel_wait_bit()`, `intel_clear_bit()`, `intel_set_bit()`.
  - SHIM ownership/state: `intel_shim_glue_to_master_ip()`, `intel_shim_master_ip_to_glue()`, `intel_shim_init()`, wake helpers, sync helpers.
  - Link PM: `intel_link_power_up()` computes `SYNCPRD`/clock source from `prop->mclk_freq` and `SDW_SHIM_LCAP_MLCS_MASK`; `intel_link_power_down()` mirrors teardown.
  - PCM/DAI path: `intel_pdi_init()`, `intel_pdi_get_ch_cap()`, `intel_pdi_shim_configure()`, `intel_pdi_alh_configure()`, `intel_hw_params()/prepare()/hw_free()/trigger()`, `intel_register_dai()`.
  - Debugfs lets users dump registers and override bus `m_data_mode` / `s_data_mode`, explicitly tainting the kernel.
- Dependencies/integration:
  - Built around `struct sdw_intel`, `struct sdw_cdns`, `struct sdw_bus`, ALSA SoC DAI ops, and Intel platform callbacks in `link_res->ops`.
  - Uses SoundWire core stream APIs (`sdw_stream_add_master/remove_master`) and Cadence helpers (`sdw_cdns_*`).
  - Consumed through the hw-ops table rather than directly.
- Risks:
  - Several controller assumptions are hard-coded: 10 PDIs in debugfs, PDI 2 channel-count workaround, ALH ID mapping gaps.
  - Link power sequencing depends on shared `shim_mask`/`shim_lock`; unbalanced calls are only logged.
  - `intel_hw_params()` informs DSP before `sdw_stream_add_master()` completes, so partial failures can leave external state needing recovery.
  - Debugfs writes mutate runtime bus parameters behind kernel policy.
- Study notes: this file is the reference for pre-ACE2x Intel flow: shared SHIM ownership, ALH stream numbering, and the ASoC bridge between Intel DSP callbacks and generic SoundWire stream management.
